Hier ist eine **Architektur‑Skizze** für mehrere **State‑Domänen mit Angular Signals**, die sauber entkoppelt, skalierbar und testbar ist (ohne NgRx‑Overhead). Ich zeige dir:

1) **High‑Level‑Diagramm**  
2) **Ordnerstruktur**  
3) **Rollen & Abhängigkeiten**  
4) **Code‑Skeletons** (Auth, Cart, Events, Coordinator, UI)  
5) **Cross‑Domain‑Flows** (z. B. Logout leert Cart)  
6) **Best Practices & Anti‑Patterns**

---

## 1) High‑Level‑Diagramm

```
┌────────────────────┐        ┌────────────────────┐
│  AuthStateService  │        │  CartStateService  │
│  (user, roles, …)  │        │  (items, total,…)  │
└─────────┬──────────┘        └─────────┬──────────┘
          │                               │
          │ emits/consumes                │ emits/consumes
          ▼                               ▼
        ┌───────────────────────────────────────┐
        │            AppEventsService           │
        │  (Domain Events / Event Aggregation) │
        └─────────┬────────────────────────────┘
                  │
                  ▼
        ┌──────────────────────────┐
        │     AppCoordinator       │
        │ (orchestriert Flows,     │
        │  cross-domain effects)   │
        └─────────┬────────────────┘
                  │
         reads/sets signals
                  │
      ┌───────────▼───────────┐
      │     UI/Features       │
      │  (Header, Pages, …)   │
      └────────────────────────┘
```

**Idee:** Jede Domäne hat ihren eigenen State‑Service (Signals, computed, Mutationen).  
**Cross‑Domain‑Interaktionen** laufen über **Events** und einen **Coordinator**, nicht durch direkte, zyklische Abhängigkeiten.

---

## 2) Ordnerstruktur (Beispiel)

```
src/app/
  core/
    state/
      auth/
        auth-state.service.ts
      cart/
        cart-state.service.ts
      ui/
        ui-state.service.ts
      events/
        app-events.service.ts          // Domain Events
      coordinator/
        app-coordinator.service.ts     // Cross-domain Orchestrierung
    adapters/
      api/
        auth-api.service.ts
        cart-api.service.ts
      storage/
        storage.service.ts             // localStorage/Session/IndexedDB
  features/
    header/
      header.component.ts
    cart/
      cart-page.component.ts
    auth/
      login-page.component.ts
```

---

## 3) Rollen & Abhängigkeiten

- **Domänen‑State‑Services** (`AuthStateService`, `CartStateService`, `UiStateService`):  
  *Halten Signals, computed Selektoren, und bieten Mutationsmethoden.*  
  > **Keine** cross‑domain Logik hier hinein mischen.

- **AppEventsService**:  
  *Zentrale, typsichere Event‑Aggregation (z. B. `UserLoggedOut`, `CartCleared`).*  
  > Entkoppelt Domänen — keine direkten Imports der Services untereinander nötig.

- **AppCoordinatorService**:  
  *Abonniert Events (Signals/effects) und orchestriert domänenübergreifende Flows*  
  (z. B. „Logout → Cart leeren“, „Login → Cart rehydrieren“).

- **Adapter/Repositories**:  
  *Alle externen Zugriffe (HTTP, Storage) kapseln – sauber testbar und austauschbar.*

---

## 4) Code‑Skeletons

> **Hinweis:** Alles **standalone‑fähig**, `providedIn: 'root'`. Die Beispiele sind minimal gehalten und fokussieren auf den Architekturgedanken.

### 4.1 AuthStateService

```ts
import { Injectable, signal, computed } from '@angular/core';

export interface User {
  id: string; firstName: string; lastName: string; roles: string[];
}

@Injectable({ providedIn: 'root' })
export class AuthStateService {
  readonly user = signal<User | null>(null);
  readonly isLoggedIn = computed(() => this.user() !== null);

  setUser(user: User | null) { this.user.set(user); }
  clearUser() { this.user.set(null); }
}
```

### 4.2 CartStateService

```ts
import { Injectable, signal, computed } from '@angular/core';

export interface CartItem { id: string; title: string; price: number; qty: number; }

@Injectable({ providedIn: 'root' })
export class CartStateService {
  readonly items = signal<CartItem[]>([]);
  readonly count = computed(() => this.items().reduce((s, i) => s + i.qty, 0));
  readonly total = computed(() => this.items().reduce((s, i) => s + i.qty * i.price, 0));

  add(item: CartItem) {
    this.items.update(list => {
      const idx = list.findIndex(x => x.id === item.id);
      if (idx < 0) return [...list, item];
      const copy = [...list];
      copy[idx] = { ...copy[idx], qty: copy[idx].qty + item.qty };
      return copy;
    });
  }
  clear() { this.items.set([]); }
}
```

### 4.3 AppEventsService (Domain Events, typsicher)

```ts
import { Injectable, signal } from '@angular/core';

// Beispielhafte App-Events
export type AppEvent =
  | { type: 'UserLoggedIn'; payload: { userId: string } }
  | { type: 'UserLoggedOut' }
  | { type: 'CartRequestedHydration' }
  | { type: 'CartCleared' };

@Injectable({ providedIn: 'root' })
export class AppEventsService {
  // Event-Stream als append-only Signal (einfach, performant)
  private readonly _events = signal<AppEvent[]>([]);
  readonly events = this._events.asReadonly();

  emit(e: AppEvent) {
    // nur anhängen, ggf. Rotationsstrategie einbauen
    this._events.update(arr => [...arr, e]);
  }
}
```

> Alternative: Statt einer Liste könntest du auch ein **„latest event“ Signal** halten, oder ein lightweight EventBus mit `Subject` (RxJS) verwenden. Mit Signals bleibt es aber 100% Angular‑nativ.

### 4.4 AppCoordinatorService (Cross‑Domain Orchestrierung)

```ts
import { Injectable, effect, inject, untracked, isDevMode } from '@angular/core';
import { AuthStateService } from '../auth/auth-state.service';
import { CartStateService } from '../cart/cart-state.service';
import { AppEventsService } from '../events/app-events.service';

@Injectable({ providedIn: 'root' })
export class AppCoordinatorService {
  private readonly auth = inject(AuthStateService);
  private readonly cart = inject(CartStateService);
  private readonly events = inject(AppEventsService);

  constructor() {
    // 1) Reagiere auf Auth-Änderungen (Signal -> Effect)
    effect(() => {
      if (!this.auth.isLoggedIn()) {
        // Logout-Flow: Cart leeren
        this.cart.clear();
        // Event emittieren (z. B. für Telemetrie)
        untracked(() => this.events.emit({ type: 'CartCleared' }));
      } else {
        // Login-Flow: ggf. Warenkorb laden (Event triggern)
        untracked(() => this.events.emit({ type: 'CartRequestedHydration' }));
      }
    });

    // 2) Reagiere auf App-Events (Signal -> Effect)
    effect(() => {
      const all = this.events.events(); // Liste der Events
      const last = all[all.length - 1];
      if (!last) return;

      switch (last.type) {
        case 'CartRequestedHydration':
          // Beispiel: cart aus Storage/API laden (Adapter aufrufen)
          // untracked(async () => this.cart.setItems(await this.repo.load()));
          if (isDevMode()) console.debug('[Coordinator] hydrate cart …');
          break;
      }
    });
  }
}
```

> **Wichtig:** Der Coordinator importiert **State‑Services und Events**, die Domänen selbst importieren aber **nicht** gegenseitig. So vermeidest du Zyklen und hältst Grenzen sauber.

### 4.5 UI‑Beispiel: Header

```ts
import { Component, inject } from '@angular/core';
import { AuthStateService } from '../../core/state/auth/auth-state.service';
import { CartStateService } from '../../core/state/cart/cart-state.service';

@Component({
  standalone: true,
  selector: 'app-header',
  template: `
    <header>
      <span *ngIf="auth.isLoggedIn()">Hallo!</span>
      <span>Cart: {{ cart.count() }} · Total: {{ cart.total() | currency:'EUR' }}</span>
    </header>
  `
})
export class HeaderComponent {
  readonly auth = inject(AuthStateService);
  readonly cart = inject(CartStateService);
}
```

---

## 5) Cross‑Domain‑Flows (Beispiele)

- **Logout → Cart leeren**  
  Im **Coordinator** über `effect()` auf `auth.isLoggedIn()` reagieren → `cart.clear()`.

- **Login → Cart rehydrieren**  
  Coordinator emittiert `CartRequestedHydration` → Adapter (API/Storage) lädt Cart → `cart.items.set(...)`.

- **Theme‑Wechsel → DOM aktualisieren**  
  `UiStateService.theme` → Effect setzt `document.body.dataset.theme`.

- **Auth‑Rolle ändert sich → Feature Flags**  
  Coordinator oder UI liest `auth.user().roles` und schaltet Navigation/Buttons.

---

## 6) Best Practices & Anti‑Patterns

### ✅ Best Practices
- **Domänen trennen**: je Domäne **eigener State‑Service**.  
- **Selektoren via `computed()`**: keine Logik ins Template auslagern.  
- **Mutation kapseln**: nur über Methoden (`add`, `clear`, `setUser`), nicht von außen `set()` auf Signals.  
- **Orchestrierung zentral**: cross‑domain im **Coordinator**, nicht in Domänen selbst.  
- **Events verwenden**: lose Kopplung; Tests werden einfacher.  
- **SSR‑Sicherheit**: Browser‑APIs nur in Effekten mit `isPlatformBrowser`.  
- **Scoping**: Feature‑States optional **route‑scoped** providen (Lazy Loading).

### ❌ Anti‑Patterns
- **„God‑Service“**: Ein riesiger `AppStateService` mit allen Domänen.  
- **Zyklische Importe**: Auth ↔ Cart gegenseitig importieren.  
- **Späte `inject()` Aufrufe tief in Methoden**: Abhängigkeiten sichtbar halten (Felddatenelemente oben).  
- **Storage/HTTP direkt im State‑Service**: dafür **Adapter/Repos** nutzen.

---

## Möchtest du…  
- eine **konkrete Implementierung** mit Storage‑Adapter (localStorage), **API‑Adapter** und **Guard/Resolver**?  
- oder eine **minimalistische Variante** ohne Event‑Aggregator, bei der der Coordinator nur über **Signals** orchestriert?  

Ich passe die Skizze gerne an deine Domänen (z. B. Auth, Checkout, Katalog, UI/Theme) und euer Modul‑/Routing‑Setup an.
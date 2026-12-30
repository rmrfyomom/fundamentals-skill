---
name: fundamentals
description: Universal code style and architecture rules, for any language or framework. Use when writing, structuring, refactoring, or reviewing code, including starting a new app, adding a feature, deciding where state and logic should live, or designing the API between a client and a server.
---

# Fundamentals

## The app is a tree

**Grow features as straight branches.** Each unit (component, driver, class, module) owns its state, logic, and effects, and depends only on what is inside it or above it. A **cross-link** is logic that ties one branch to another. Cross-links are fragile because the tree doesn't show them: move or remove one branch and another breaks.

- **Align with the fundamental branches.** Find the few things the app is really made of (session, viewport, document) and grow each feature on the one it belongs to. A feature that needs many cross-links is in the wrong place, or the tree is missing a branch.
- **Share at the fork.** When branches must share something, their nearest common parent holds the minimum they share, and nothing else. Pass down the specific thing a child needs, never the parent itself. A child that holds its parent can reach every other branch through it.
- **Keep the root almost empty.** The root is where every branch meets, so logic there can tie anything to anything. It should be mostly providers, drivers (units that run one concern and render nothing), and features.
- **The tree is made of instances, not files.** A `Button` in the header and a `Button` in checkout are two separate leaves that share a definition, which is not a cross-link. One store imported by both is a single instance reached from two branches, which is.

**Check:** can you delete a branch by removing its line, without fixing any other branch?

```tsx
// Bad: an effect in the root ties two branches together
function App() {
  const [user, setUser] = useState<User | null>(null);
  const [shapes, setShapes] = useState<Shape[]>([]);
  useEffect(() => { if (!user) setShapes([]); }, [user]);
  return (
    <>
      <Account user={user} onChange={setUser} />
      <Canvas shapes={shapes} onChange={setShapes} />
    </>
  );
}

// Good: the canvas grows on the session branch, so logout removes it
function App() {
  return (
    <SessionProvider>
      <Account />
      <SignedIn>
        <Canvas />
      </SignedIn>
    </SessionProvider>
  );
}
```

The same tree exists without React: an object is a branch, and the objects it creates are its children.

| React | OOP |
|---|---|
| Provider | Object the parent creates and passes to its children |
| Mount / unmount | Construct / dispose |
| Conditional rendering | The object exists or it doesn't |
| Changing `key` | Replacing the instance |

```ts
// Bad: the player reaches into other branches
class Player {
  private health = 100;
  constructor(private hud: Hud, private music: Music) {}
  takeDamage(amount: number) {
    this.health -= amount;
    this.hud.setHealth(this.health);
    if (this.health < 20) this.music.play("danger");
  }
}

// Good: the fork holds the one thing they share
class Game {
  private health = new Health(100);
  private player = new Player(this.health); // changes it
  private hud = new Hud(this.health);       // shows it
  private music = new Music(this.health);   // reacts to it
}
```

### One unit, one job

**Prefer many small units that each do one thing over one that does many.** A unit with one job can be understood, replaced, or deleted on its own.

- **Use the "and" test.** Describe the unit in one sentence. If you need "and", or a vague word like "manages" or "handles", it is probably several units.
- **A unit is either glue or a leaf.** Glue creates children, connects them, and holds the minimum they share. Its children can be leaves, more glue, or a mix. Leaves do the actual work. Most units are glue, and connecting its children is glue's one job.
- **The parent plugs it in.** A reusable unit owns how it works, not what it is connected to. It takes values and reports changes, and the parent connects those to a form, router, store, or event bus. Write that connection inline in the parent, even when several parents repeat it. Don't wrap it into a new unit like `ContactField`: that ties a general unit to one use, and the repeated lines are harmless. Test: could you use the unit somewhere without that library or context?
- **One feature, one line.** In glue, each feature should appear as one line whose name says what it is. If you have to scan up and down to collect its pieces (a variable here, two elements there; in a class, a field, a method, and a line in `dispose()`), nothing marks them as one feature, and the next edit will miss one. Move them into a unit named after the feature. If no honest name fits, you grouped the wrong pieces.
- **Count jobs, not lines.** A long leaf that does one thing is fine. Splitting it only creates pieces that depend on each other.

```tsx
// Bad: only works inside a React Hook Form form
function ContactPicker({ name, control }: Props) {
  const contacts = useContacts();
  return (
    <Controller name={name} control={control} render={({ field }) => (
      <Select value={field.value} onChange={field.onChange} options={contacts} />
    )} />
  );
}

// Good: works anywhere, and each form connects it inline
function ContactPicker({ value, onChange }: Props) {
  const contacts = useContacts();
  return <Select value={value} onChange={onChange} options={contacts} />;
}

<Controller name="contact" control={control} render={({ field }) => (
  <ContactPicker value={field.value} onChange={field.onChange} />
)} />
```

### Clean up by growing deeper

When a unit gets messy, split it into children on the same branch instead of moving its logic sideways into something other branches touch. The mess gets smaller at each level, and nothing outside the branch has to know.

- **Push state and variables down.** What only one part uses belongs in that part. Look for groups of state, variables, effects, and handlers that only touch each other: each group is a child waiting to be extracted. A variable created so that several places can use it is a strong hint: if those places are only part of the unit, they are probably one child. If the whole unit uses it, leave it. In a class, look for fields that only some of the methods use.
- **Turn conditions into branches.** Instead of checking `if (user)` throughout a unit, check once and mount a child that can assume it. The same works for loading, permissions, and modes.
- **Let lifetime do the cleanup.** State that must reset together should live in a unit that is created and destroyed together, not be reset by hand.
- **Every level must own something:** state, an effect, a condition, or a lifetime. A layer that only forwards props is length, not growth.
- **Redesign the parts that touch.** If groups are visible but a few places tie them together, don't leave the unit whole because of that. Change those places until the split works: move the shared piece to the fork, nest one group inside the other, or let each side react on its own. The tree comes first, and the code at the contact points adapts to it. Redesign the code you are already changing. Elsewhere, point it out instead.
- **Don't split what is truly one thing.** If two children would still have to sync on almost everything after a redesign, they are one unit. Touching in a few places does not count.
- **A hook or a base class is not a branch.** Use them to reuse a mechanism (`useDebounce`, `Disposable`) or when the framework requires it, not to hide a mess. The state still lives in the same component or object, so the mess only has a new address.
- **Finish the split.** Once part of a unit's logic moves into a child, the rest usually belongs in children too. Otherwise the unit is half glue, half leaf. Only logic about how the children relate stays.

```tsx
// Scattered: nothing says these three lines are one feature
function OrderHeader({ order }: Props) {
  const late = order.dueAt < Date.now();
  return (
    <header>
      <h1>{order.title}</h1>
      <Icon name={late ? "alert" : "clock"} />
      <span className={late ? "red" : "gray"}>{late ? "Late" : "On time"}</span>
    </header>
  );
}

// Clear: one feature, one line
function OrderHeader({ order }: Props) {
  return (
    <header>
      <h1>{order.title}</h1>
      <DueStatus dueAt={order.dueAt} />
    </header>
  );
}
```

```tsx
// Dirty: three concerns in one body, reset by hand
function Chat({ roomId }: Props) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [draft, setDraft] = useState("");
  const [menuOpen, setMenuOpen] = useState(false);
  useEffect(() => joinRoom(roomId, setMessages), [roomId]);
  useEffect(() => { setDraft(""); setMenuOpen(false); }, [roomId]);
  // ...and the markup for all of it
}

// Clean: each child owns its part, and a new room starts fresh
function Chat({ roomId }: Props) {
  return (
    <RoomProvider key={roomId} roomId={roomId}> {/* messages, connection */}
      <RoomMenu />    {/* menuOpen */}
      <MessageList />
      <Composer />    {/* draft */}
    </RoomProvider>
  );
}
```

```tsx
// Three groups touch in one function
const send = () => {
  setMessages([...messages, draft]);
  setDraft("");
  listRef.current?.scrollToBottom();
};

// Redesigned: each group handles its own side of sending
<MessagesProvider>  {/* messages, send(text) */}
  <MessageList />   {/* scrolls down when your message appears */}
  <Composer />      {/* draft, clears itself after sending */}
</MessagesProvider>
```

```ts
// Dirty: every field may be empty, and close() must remember them all
class Editor {
  private doc: Doc | null = null;
  private socket: Socket | null = null;
  private undoStack: Edit[] = [];
  undo() { if (!this.doc) return; /* ... */ }
  save() { if (!this.doc || !this.socket) return; /* ... */ }
  close() {
    this.socket?.close();
    this.socket = null;
    this.doc = null;
    this.undoStack = [];
  }
}

// Clean: the editor only knows whether a session is open
class Editor {
  private session: Session | null = null;
  open(doc: Doc) { this.close(); this.session = new Session(doc); }
  close() { this.session?.dispose(); this.session = null; }
}

// Inside a session the document always exists
class Session {
  private history: History; // undo stack
  private sync: Sync;       // socket
  constructor(doc: Doc) {
    this.history = new History(doc);
    this.sync = new Sync(doc);
  }
  dispose() { this.sync.dispose(); }
}
```

```ts
// Half split: history moved out, connection logic stayed behind
class Session {
  private history: History;
  private socket: Socket;
  private retries = 0;
  undo() { this.history.undo(); this.socket.send(this.doc); }
  private reconnect() { this.retries++; /* ... */ }
}

// Finished: only glue is left
class Session {
  private history: History;
  private sync: Sync; // socket, retries
  undo() { this.history.undo(); this.sync.push(); }
}
```

### No loose helpers

**Don't scatter small reusable helpers around the app.** Nobody remembers they exist, so they get written again and pile up as junk. A loose helper is a cross-link at the code level: branches depend on it, but the tree doesn't show it.

Before reusing logic, decide which kind it is. **If it changed, would every copy have to change too?**

- **No: it is a mechanism.** It is *how* something is done, and it would be the same in any app (parsing a URL, clamping a number, rendering markdown). Copies are harmless.
  - Small: inline it.
  - Bigger: use the platform or a vendor library. Prefer a few broad libraries over many tiny ones, so there is less to remember.
  - Nothing fits: build your own library, usually a package in the monorepo. Give it one topic (`url`, not `utils`), and keep it unaware of the app.
- **Yes: it is business logic.** It is *what you decided*, and you may change it (a discount, a route shape, a storage key, a date format). Never copy it, however small. It belongs to the unit that owns the concept, and others ask that unit. When several apps need it, the owner is a monorepo package named after the concept (`pricing`).

One line can hold both. In `new URL(link).searchParams.get("room")`, the parsing is a mechanism, but the name `"room"` is a decision and needs an owner.

**Shared building blocks live in a library too.** A `Button` used by several branches knows nothing about the app and gets everything through props. Don't keep its file inside one of those branches: if the header imports it from `checkout/`, deleting checkout breaks the header.

**A helper repeated inside one unit often means a missing child.** Check whether the calls are really the same small unit used several times.

```tsx
// Repeated helper
function Trip({ from, to }: Props) {
  const label = (d: Date) => d.toLocaleDateString("en", { month: "short", day: "numeric" });
  return <p><b>{label(from)}</b> to <b>{label(to)}</b></p>;
}

// Missing child found, and it owns the date format
function Trip({ from, to }: Props) {
  return <p><DateLabel date={from} /> to <DateLabel date={to} /></p>;
}
```

### Refactor from the root down

Use this when asked to clean up an app or a whole branch. Start at the top, because a split there decides what the units below are.

1. **Map the tree.** Write down the root, its branches, and the cross-links between them. Keep the list in a file and update it as you go.
2. **Fix the current unit,** starting with the root, until it has one job and its children have no cross-links between them.
3. **Go deeper only if the fix needs it.** Change just enough in the child, then come back and finish.
4. **Then take its children one branch at a time,** and repeat down to the leaves. If a child shows that the split above it was wrong, go back up and fix that first.

- **Take small steps that keep the app working.** Behavior stays the same, and the tests pass before the next step. Report bugs you find instead of fixing them along the way.
- **Pause for review after each main branch.** A wrong split near the top affects everything below it.
- **Stop when a unit is clean.** It passes the "and" test, and you can delete any of its branches without fixing another. Don't keep splitting after that.

## Contracts

**Put a contract between parts you want to swap.** A contract says what one side can expect from the other, and nothing about how it's done. Any implementation that follows it can replace another without changes on the other side.

- **Always between client and server,** and between any other parts that run separately, even if you never plan to swap them. Without a contract, a mismatch shows up only when it breaks at runtime. In a monorepo, both sides import the same contract package, so most mismatches become type errors instead.
- **Elsewhere, for real moving parts.** A part is moving if you can name a second implementation you would actually try. Inside one app, a unit's props or public methods are usually contract enough.
- **Contract first.** Write it before implementing either side. When it needs to change, change the contract first, then both sides.
- **One place, owned by neither side.** Usually a package in the monorepo. If the sides use different languages, write it as a neutral schema (such as OpenAPI) and generate the types.
- **Describe the need, not the technology.** If the contract mentions a vendor, model, or engine, only that one will ever fit.
- **Cover behavior, not only shapes.** Include errors, streaming, and how long a call may take. Two servers with the same methods are not swappable if one answers in a second and the other needs a minute the client doesn't expect.
- **Choose the implementation in one place,** such as a URL or one line in the root.
- **Share the tests.** Once there is a second implementation, write one set of tests against the contract and run every implementation through it.

```ts
// Bad: only one vendor can ever fit
interface GameServer {
  sendPrompt(prompt: string, openaiModel: string): Promise<ChatCompletion>;
}

// Good: says what the game needs; cloud or local AI can both do it
interface GameServer {
  startGame(setup: GameSetup): Promise<GameState>;
  takeTurn(gameId: string, action: string): Promise<TurnResult>;
}
```

**Check:** can you swap the implementation by changing one line, without touching the other side?

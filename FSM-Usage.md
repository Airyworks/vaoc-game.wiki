## FSM(Finite State Machine) Usage
### Basic
```typescript
import { FSM, ISTATES } from '@/animation/fsm'

const states: ISTATES = {
  a: {
    events: {
      onAfter: () => {},
      onLeave: () => {}
    },
    transitions: {
      toB: () => 'b'
    }
  },
  b: {
    events: {
      onBefore: (ev: string) => { console.log('I\'m going to B') },
      onEnter: (ev?: string, last?: string, next?: string) => { console.log('I\'m coming to B') }
    },
    transitions: {
      toC: 'c',
      toA: (really: boolean, arg?: any) => {
        if (really) { return 'a' }
        else { return arg ? 'a' : 'b' }
      }
    }
  },
  c: {
    // no events property
    transitions: {
      toB: () => 'b'
    }
  }
}

const fsm = new FSM(states, 'a')

// Usage in async function
await fsm.transVia('toB')                     // is b
await fsm.transVia('toC')                      // is c
await fsm.transVia('toB')                     // is b
fsm.gotoState('a')                             // is a, same as fsm.current = 'a'
fsm.reset()                                    // is a
fsm.current = 'b'                              // is b
await fsm.transVia('toA', true)                // call transition with an arg

fsm.current                 // return 'a'
fsm.current = 'c'           // set to 'c', same as gotoState('a')
// TODO: fsm.updateStates(states)    // update to new states

```

`new FSM()` receive two args, `ISTATES` for define states and their transitions, and a `string` for its initial state name.
States has indices of `string`s and properties of an interface with (optional) `'events'` and (optional) `'transitions'` indices.  
`'events'` contains hook functions with (optional) event name, (optional) current state name and (optional) next state name as args, and return `void`.  
`'transitions'` contains a simple string refers to state name or functions receive any args you like and return state name you want to go to.  

#### Call events order
Assume event is state A -> state B

| event name | order<sup>*</sup> in transition | order in goto |
|:---:|:---:|:---:|
|A.onLeave()|1|1|
|A.onAfter()|2|/|
|B.onBegin()|3|/|
|B.onEnter()|4|2|

**order<sup>*</sup>**: 1 means it is invoked first, 2 behind it, and so on.

### Support of Promise and async/await

```typescript
const states: ISTATES = {
  a: {
    events: {
      async onBegin() { await new Promise<void>((res) => {
        setTimeout(() => {
          res()
        }, 5000)
      }) },
      async onLeave(ev?: string, last?: string, next?: string) { await new Promise<void>(() => {}) }
    },
    transitions: {
      async toA(input: string) { return new Promise<string>(() => 'a') }
    }
  },
  b: {
    transitions: {
      toA: 'a'
    }
  }
}

const fsm = new FSM(states, 'b')
fsm.transVia('toA')       // return a promise<FSM>
fsm.isPending   // return true
fsm.current     // is 'b'
// five seconds later
fsm.current     // is 'a'
fsm.isPending   // return false

await fsm.transVia('toA') // if is in an async function ...
```
If the event is an async function, FSM will wait for it has been resolved, then change state to the next. 

### **this** in FSM and state store
All the events and transitions function bind `this` on their state. The state storage stores at `this.store`. **NOT** recommend to use `this.events` or `this.transitions` to access events and transitions. 
```typescript
const states: ISTATES = {
  a: {
    store: {
      varA: 0
    },
    events: {
      async onLeave(ev?: string, last?: string, next?: string) { await new Promise<void>((res) => {
        (this as any).store.varA ++
        res()
      }) }
    },
    transitions: {
      toA(input: string) {
        (this as any).store.varA --
        return 'a'
      }
    }
  }
}
```
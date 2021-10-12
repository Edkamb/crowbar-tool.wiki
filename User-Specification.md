# User Documentation
## Specification
*Crowbar* support asynchronous contracts (in interfaces), synchronous contracts and object invariants (in classes) and cooperative contracts (mixing both).
### Object Invariants
Object invariants are expressions that have to hold at every point a method gains control over the object, i.e., at every method start and every reactivation after an `await` statement. It has to be proven to hold at every method termination, every suspension at an `await` statement and after the initial block terminates.

Object invariants are specified with two annotations
* `[Spec: ObjInv(inv)] class ...` specifies that `inv` is an object invariant. 
* `[Spec: Requires(req)] class ...` specifies that `req` is a precondition for object creation, i.e., it has to hold upon object creation. 

The proof obligation of the initial block states that if `req` holds after creation, then `inv` holds after executing the initial block `init`.

The default specification pair is `true`/`true`.

### Loop Invariants
Loop invariants are predicates that have to hold at the beginning and end of each loop iterations.#

They are annotated using `[Spec: WhileInv(e)] while...`

The default loop invariant is `true`.

### Asynchronous Contracts
Asynchronous method contracts are pre-/postcondition pairs at the *interface* level. The precondition describes only the parameters and the postcondition described the return value (and can use the parameters to do so). Each caller must adhere to the precondition for an *asynchronous call* with `!`, which is automatically added to the proof obligation by the system. Example:

```
interface I{
   [Spec: Requires(i >= j)] 
   [Spec: Ensures(result == i+j)] 
   Int add(Int i, Int j);
}
```
The default contract is `true`/`true`.

### Synchronous Contracts
Synchronous method contracts are pre-/postcondition pairs at the *class* level. The precondition describes only the fields and the postcondition described the return value and the fields of the class. Each caller must adhere to the precondition for a synchronous call with `.`, which is automatically added to the proof obligation by the system. Each such caller must *additionally* adhere to the asynchronous contract.
Contract may use `old` and `last` to refer to the prestate  before method execution (`old`) or before the last suspension (`last`).

Example:
TBD

### Cooperative Contracts
TBD

### Functional Contracts
TBD
Welcome to the *Crowbar* documentation. *Crowbar* is a deductive verification system for [ABS](abs-models.org).

# Installation
A prepackacked `.jar` file is available at TBD.

To compile and package the latest code in the master branch, run (on a Linux system)
```
git clone https://github.com/Edkamb/crowbar-tool.git .
./gradlew shadowJar
java -jar build/libs/crowbar-1.0.0-all.jar --help
```

*Crowbar* needs a SMT-solver using the [SMT-LIBv2](https://smtlib.cs.uiowa.edu/) input format. It attempts to use [Z3](https://github.com/Z3Prover/z3) or [CVC4](https://cvc4.github.io/) using the `z3` or `cvc4` command. To use another command or solver, set the `-s` flag.

# Examples

```
module CallS;

interface GcdI { 
  [Spec : Requires(p1 >= 0)] [Spec : Requires(p2 >= 0)] 
  [Spec : Ensures(result >= 0)] 
  Int gcd(Int p1, Int p2);
}

interface LogI { 
  [Spec : Requires(p1 > 0)] [Spec : Ensures(result > 0)] 
  Int log(Int p1);
}


[Spec : Requires(log != null)] [Spec : ObjInv(log != null)] 
class GcdC(LogI log) implements GcdI{ 
  Int gcd(Int p1, Int p2){
    Int a = p1;
    Int b = p2;
    Int ret = 0;

    if (a == 0){ ret = b; } 
    else {
      [Spec: WhileInv(b >= 0 && a > 0 && log != null)]
      while(b != 0){
        if( a > b ) a = a-b;
        else        b = b-a;
      }
      log!log(a);
      ret = a;
    }
    return ret;   
  } 
}

[Spec : Requires(this.f == 0)] [Spec : ObjInv(this.f >= 0)]
class LogC(Int f) implements LogI{  
  [Spec: Ensures(result == this.f)]
  Int log(Int p1){
    this.f = this.f + p1;
    return this.f;
  }
}


{
  LogI log = new LogC(0);
  GcdI gcd  = new GcdC(log);
  Fut<Int> f = gcd!gcd(10,5);
}
```

# Known Bugs

# Theory and Background
Crowbar does currently not support history-based specification with first-order logic. For such specifications, you can use [KeY-ABS](https://abs-models.org/tutorial_pdfs/KeY-ABS.pdf), Crowbar's predecessor system.

Crowbar is based on [Behavioral Program Logic](https://doi.org/10.1007/978-3-030-29026-9_22), a generalization of dynamic logic and takes a lot of inspiration (and experiences from the development team) from [KeY](https://www.key-project.org/). For the theory of cooperative contracts, we refer to [this](https://doi.org/10.1007/978-3-030-64354-6_4) paper, for Session Types for Active Objects, an introduction is available [here](https://doi.org/10.1007/978-3-319-47846-3_19).
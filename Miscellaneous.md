## Miscellaneous
`Revised : 31 Oct 2019`

This page aims to share technical knowledge among potential members of the mars-sim developer team. 

### A. Logging in MSP
- Use logger instead of `system.out.println` statement. In particular, use LogConsolidated class.

> LogConsolidated.log(Level.CONFIG, 0, sourceName, "The clockListenerExecutor has died. Restarting...");

Note: as of `3.1.0-b2`, we begin adopting the use of [Google Flogger](https://github.com/google/flogger) within LogConsolidated for optimizing logger statement that are repetitive in nature.

- Use FINE, FINER, FINEST level for logging in sensitive places, for instance in a loop. To improve performance: 

Do something like :

>      if (logger.isLoggable(Level.FINEST) {
>          //log at finest level
>          LogConsolidated.log(Level.FINEST, 0, sourceName, "A test.");
>      }

In catch blocks, always join the exception trace in the log, it makes the life easier when debugging, so use :
>     try {
>         some code
>     } catch(Exception e) {
>         LogConsolidated.log(Level.SEVERE, 0, sourceName, "a msg.", e);
>     }

### B. Data Persistence
As of v3.1.0-b1, we are using Java Serialization to persist data. The `Inventory` class is responsible for tracking and storing all the units and resources of a settlement. 

In future, we may switch to saving data in a relational database such as JDBC, Hibernate, [Apache Derby](https://db.apache.org/derby/)... However, the complexities of integrating those tools are sometimes not as worthy for the needs of persistence in our case at this point.

See open source frameworks such as [DB4o](https://github.com/lytico/db4o) that persists Java beans and manage persistent data easily:

>     ObjectContainer db=Db4o.openFile("database.db");
>        try {
>            Data test1 = new Data("Sebastien",26);
>     
>            //persist test1 object
>            db.set(test1);
>     
>            }
>        finally {
>            db.close();
>        }

### C. Automatic Code Review

In future, we may experiment with integrating one or more [Code Review tools](https://github.com/oswetto/LoboEvolution/wiki/Why-use-Automatic-Code-Review-Tools%3F) out there. 

Feel free to post any tips, tricks, cool tools, useful frameworks here.

### D. Overriding equal() and hashCode()

We uses equal() (and thus hashCode()) a lot in mars-sim.

For instance, a person A arrives at a settlement X. The core engine needs to know if person A is registered as a citizen in settlement X. If it's true, then person A should be assigned with a quarters of his own. In this case, his registered home town is also settlement X. 

```
if (person.getAssociatedSettlement().equals(thisSettlement)) ...
```

So, the equal() and hashCode() will do the comparison and it should return true.

Now suppose person A has a trading mission and arrives at settlement Y. In this case, the above condition would be false.  

In many cases, we need to compare two objects to see if they are the same. 

Coordinates (x0, y0) is the same as Coordinates (x1, y1) if and only if x0 = x1 and y0 = y1.

So in this case, we must override equal() and hashCode() in Coordinates class to compare NOT the object reference but the actual value.

In other cases, we should keep the original equal() and hashCode().

If there are two settlements having the same name but different coordinates on Mars, we'll need to rewrite equal() and hashCode() to discern that distinction.

See this [article](https://www.ibm.com/developerworks/java/library/j-jtp05273/index.html) on how to define and refine writing the methods of hashCode() and equals() effectively and correctly.

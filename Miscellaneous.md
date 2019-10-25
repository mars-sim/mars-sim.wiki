## Miscellaneous
`Revised : 25 Oct 2019`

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

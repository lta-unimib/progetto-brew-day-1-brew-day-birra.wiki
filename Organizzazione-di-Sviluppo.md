# Processo Software

Si applica una versione semplificata di Scrum.

# Branch Strategy

Una branch master, con il codice stabile. Una branch per ogni sprint (associato ad una milestone), da cui si forkano le varie branch che contengono le feature della milestone. Ogni k merge / commit sulla branch di sprint si rilascia una preview sul master.

![branch strategy](images/gitflow.png)
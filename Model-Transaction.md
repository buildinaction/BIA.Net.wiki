## Usage in standard BIA project:

Use it in a service like that:
```csharp
bool wasInTransaction = GenericTransaction.BeginTransaction();
//Make your create, update, insert or delete
GenericTransaction.EndTransaction(wasInTransaction);
```



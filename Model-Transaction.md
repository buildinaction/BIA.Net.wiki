

Usage in standard BIA project:

use it in a service like that:
`            bool wasInTransaction = GenericTransaction.BeginTransaction();`
            `//Make your create, update, insert or delete`
            `GenericTransaction.EndTransaction(wasInTransaction);`

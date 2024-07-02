# SQLite

[My SQLite memos](https://github.com/wurzelsand/Verschiedenes/wiki/SQLite)

[sqflite](https://pub.dev/packages/sqflite)

## Save a table with SQLite

<a><img src="images/my_sqlite.png" width=270></a>

Create a class that is suitable for storing your data, here it is the class `DataPair`. `Map<String, Object?>` is the format for exchange with sqflite:

```dart
class DataPair {
  DataPair({this.id, required this.first, required this.second});

  int? id;
  String first;
  String second;

  Map<String, Object?> toMap() {
    return {
      'id': id,
      'first': first,
      'second': second,
    };
  }
}
```

I use [Provider](https://pub.dev/packages/provider) with `ChangeNotifier` and `notifyListeners` to synchronize the status of the database:

```dart
class MyDatabaseProvider with ChangeNotifier {

  late Database _sqlDatabase;

  Future<void> get initialized async {...}

  Future<List<DataPair>> getAll() async {...}

  Future<void> add(DataPair dataPair) async {
    ...
    notifyListeners();
  }
  ...
}
```

Determine the location for the application data and create a subfolder for the database:

```dart
import 'package:path/path.dart' as p;
import 'dart:io' as io;

io.Directory appDirectory = await getApplicationDocumentsDirectory();
io.Directory databaseDirectory = io.Directory(p.join(appDirectory.path, 'name_of_subdirectory'));

// Create directory if not exists:
databaseDirectory.createSync();

String databasePath = p.join(databaseDirectory.path, 'my_database.sql');
const tableName = 'vocabularies';
Database sqlDatabase = await openDatabase(
  databasePath,
  onCreate: (db, version) {
    return db.execute(
      'CREATE TABLE $tableName (id INTEGER PRIMARY KEY AUTOINCREMENT, first TEXT, second TEXT)',
    );
  },
  version: 1,
);
List<DataPair> table = await ...
...
```

Insert data:

```dart
int id = await _sqlDatabase.insert(
  tableName,
  dataPair.toMap(),
  conflictAlgorithm: ConflictAlgorithm.replace,
);
notifyListeners();
```

Get all data:

```dart
List<Map<String, Object?>> jsonMap = await _sqlDatabase.query(tableName);
return [
  for (final {
        'id': id as int,
        'first': first as String,
        'second': second as String,
      } in jsonMap)
    DataPair(id: id, first: first, second: second)
];
```

Get data with id = 42 from `List<DataPair>`:

```dart
final rows =
    await _sqlDatabase.query(tableName, where: 'id = ?', whereArgs: [42]);
final jsonMap = rows.firstOrNull;
switch (jsonMap) {
  case {'id': int id, 'first': String first, 'second': String second}:
    return DataPair(id: id, first: first, second: second);
  default:
    return null;
}
```

Remove data with id = 42 from both database and `List<DataPair>`:

```dart    
await sqlDatabase.delete(tableName, where: 'id = ?', whereArgs: [42]);
notifyListeners();
```

Replace the data in the row with id = 42:

```dart
DataPair dataPair = DataPair(42, 'good', 'gut');

if (dataPair.id == null) {
  return;
}
await sqlDatabase.update(
  tableName,
  dataPair.toMap(),
  where: 'id = ?',
  whereArgs: [dataPair.id],
);
notifyListeners();
```

Complete: [my_sqlite](https://github.com/wurzelsand/flutter-memos/tree/main/my_sqlite/lib)
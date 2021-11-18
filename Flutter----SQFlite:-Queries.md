(Links from Kevin + Kayla)

- https://petercoding.com/flutter/2021/03/21/using-sqlite-in-flutter/
- https://www.kindacode.com/article/flutter-sqlite/

// Read a single item by id
  // The app doesn't use this method but I put here in case you want to see it
  static Future<List<Map<String, dynamic>>> getItem(int id) async {
    final db = await SQLHelper.db();
    return db.query('items', where: "id = ?", whereArgs: [id], limit: 1);
  }
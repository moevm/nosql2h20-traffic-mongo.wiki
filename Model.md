# Model

## Схема базы данных (графическое представление нереляционной модели данных)

![model](https://github.com/moevm/nosql2h20-traffic-mongo/blob/master/docs/media/bd_model1.png)

## Коллекции:

* Node
* Way
* Relation

## Описание назначений коллекций

| Название | Описание      |
|----------|:-------------|
| Node     |Содержит информацию о точках на карте|
| Way      |Содержит информацию о дорогах на карте|
| Relation |Содержит информацию о связях дорог и точек |
    
## Описание назначений коллекций

### Node

 Название        | Тип данных  | Описание                                                         |
|:---------------|:-----------:|:-----------------------------------------------------------------|
| `_id`     | `ObjectID` | `id` точки   |
| `lon`      | `Numbers`   | Долгота точки             |
| `lat`         | `Numbers`    | Ширина точки |
| `in_ways`         | `Array`    | Пути в которых есть это нода |

### Way

| Название        | Тип данных  | Описание                          |
|:---------------|:------------:|:----------------------------------|
| `_id`     | `ObjectID` | `id` дороги   |
| `nodes`     | `Array`  | список `id` точек             |
| `traffic`     | `Numbers`  | состояние дороги(пробка)    |

### Relation

| Название        | Тип данных  | Описание                               |
|:---------------|:-----------:|:----------------------------------------|
| `_id`          | `ObjectID` | `id` отношения   |
| `memders`      | `Array` | `id` участников(дорога/точка) отношения   |

## Удельный объем информации. Оценка удельного объема информации, хранимой в модели

В графическом представлении NoSQL и SQL версии нашей модели совпадают.
Type|Size
---|---
Objectid |12 bytes
Numbers| 8 bytes

Размер одного Node = 12 + 2*8 + ways_with_nodes * 8

Размер одного Way =  12 + 8 + length_nodes_in_way * 12 + length_tags_in_way * legnth_string_of_tag
 
Размер одного Relation = 12 + 8 * length_nodes_and_ways_in_relation + length_tags_in_relation * legnth_string_of_tag

Так как количество тегов сильно разнится от объекта к объекту, то нельзя посчитать среднее для него. Также можно сказать и про количество id, которые хранятся в объектах. Поэтому выше описана конечная версия оценки размера бд


Объем нашей БД не может быть статичным, но можно посчитать, от чего он будет зависеть. 

На основе этого общий объем БД составляет:


N * (12 + 2*8 + ways_with_nodes * 8) + M * (12 + 8 + length_nodes_in_way * 12 + length_tags_in_way * legnth_string_of_tag) + L * (12 + 8 * length_nodes_and_ways_in_relation + length_tags_in_relation * legnth_string_of_tag), N, M, L >= 0.

N - кол-во Node.

M - кол-во Way.

L - кол-во Relation.


## Избыточность модели

Отсутствует избыточность данных. Это означает, что существующие данные в базе данных не могут быть образованы путем объединения или комбинирования прочих данных той же базы данных

1. Направление роста модели при увеличении количества объектов каждой сущности. От добавления элемента одной сущности не добавляются автоматически элементы других сущностей, а именно:

2. от добавления нового пользователя не добавляются автоматически записи о его постах или комментариях, но
добавление новых постов или комментариев подразумевает наличие пользователя, являющегося их автором.



## Запросы

1. Поиск всех узлов, с координатами в определенном квадрате со стороной FIND_RANGE, которые являются частью какого-то пути
```
dbnodes.find({
        'lon': {
            '$gt': y - FIND_RANGE,
            '$lt': y + FIND_RANGE
        },
        'lat': {
            '$gt': x - FIND_RANGE,
            '$lt': x + FIND_RANGE
        },
        'in_ways': {
            '$ne': []
        }
    })
 ```

SQL:
```
SELECT * FROM nodes
WHERE (nodes.lon > y - FIND_RANGE) AND (nodes.lon < y + FIND_RANGE)
AND (nodes.lat > x - FIND_RANGE) AND (nodes.lat < x + FIND_RANGE) AND (EXISTS(nodes_in_ways))
```

2. Поиск пути по id

```
db.ways.find_one({'_id': way_id}) 
```

SQL:
```
SELECT * FROM ways
WHERE ways._id = way_id
```

3. Поиск узла по id

```
db.nodes.find_one({'_id': node_id})
```

SQL:
```
SELECT * FROM nodes
WHERE nodes._id = node_id
```

4. Поиск всех объектов - relations, в которые включен конкретный объект

```
db.relations.find({'members.ref': {'$all': [id]}})
```

SQL:
```
SELECT * FROM relations
INNER JOIN members WHERE id in members.ref
```

5. Поиск всех путей, которые проходят через данный узел

```
db.ways.find({'nodes': {'$all': [id]}}) 
```

SQL:
```
SELECT * FROM ways
WHERE id in ways.nodes
```

6. Изменить список путей, частью которых является данный узел

```
dbnodes.update_one(
            {'_id': node_id},
            {'$set':
                 {'in_ways': n_ways}
             }) 
```

SQL:
```
UPDATE nodes
SET in_ways = n_ways
WHERE _id = node_id
```

7. Сохранение узлов, путей, отношений в коллекции

```
self.db.nodes.save({'_id': id,
                      'lon': lon,
                      'lat': lat,
                      'in_ways': []})

self.db.ways.save({'_id': id, 'nodes': nodes,'avg_speed': 0, 'tags': tags})

self.db.relations.save({'_id': id, 'members': members 'tags': tags})
```

SQL:
```
INSERT INTO nodes
VALUES (id, lon, lat, [])


INSERT INTO ways
VALUES (id, nodes, 0, tags)


INSERT INTO nodes
VALUES (id, members, tags)
```

## SQL Graphic

![](https://github.com/moevm/nosql2h20-traffic-mongo/blob/master/docs/media/bd_model2.png)
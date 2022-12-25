## 문서 제작 이유

- 친구 기능을 구현하면서 MongoDB의 aggregate 사용법이 어려워 정리하고자 한다.

### 알림 목록 보여주기

- MongoDB에서 User 식별은 DB 등록 시 자동으로 만들어지는 \_id: objectId()로 한다.
- user 정보에서 바뀌지 않는 것은 email 뿐이지만 개인정보를 담고 있기 때문에 \_id를 사용한다.
- 알림은 mongoDB에 저장될 때 아래와 같이 저장된다.

```javascript
// NoticeSchema
{
  _id: ObjectId(),
  requester: string,
  requested: string,
  message: string,
}

// UserSchema
{
  _id: ObjectId(),
  nickname: string,
  picture: string,
}
```

- 따라서 알림 목록(닉네임)을 가져오기 위해서는 `requested`로 `Notice Collection`에서 requester \_id를 조회한 후, `requester _id`로 `user Collection`에서 닉네임을 가져와야 한다.

#### `find` 사용하여 구현

```javascript
let notice = await Notice.find({ requested: id }, { _id: 0, requester: 1 }); // requested로 requester 찾기
const array = notice.map((item) => item.requester); // requested를 object array에서 순수 array로 변환
notice = await User.find({ _id: { $in: array } }, { _id: 0, nickname: 1 }); // requested array로 ninckname 찾기
```

- `find`를 사용하여 구현하는 경우 구현하는 방법이 간단하다. 하지만 현재 알림 유형이 친구 요청뿐이라 배제하였지만 나중에 다른 유형이 추가 될 경우, 알림 type도 같이 추가해야 하므로 복잡해질 것이다.

#### `aggregate` 사용하여 구현

```javascript
const notice = await Notice.aggregate([
  { $match: { requested: id } }, // notices Collection에서 userId: id 일치하는 정보 조회
  {
    $lookup: {
      // 다른 Collection에서 찾기
      from: 'users', // users Collection
      let: { userObjId: { $toObjectId: '$requester' } }, // $match로 조회한 정보 중에 requester를 ObjectId type으로 바꿔서 $userObjId로 저장
      pipeline: [{ $match: { $expr: { $eq: ['$_id', '$$userObjId'] } } }], // users Collection에서 _id와 $userObjId 일치하는 Document 조회
      as: 'user', // users에 찾은 정보를 $user로 저장
    },
  },
  { $unwind: '$user' }, // 찾은 정보가 배열로 저장되어 있는데 배열에서 꺼내기
  { $project: { _id: 0, nickname: '$user.nickname', picture: '$user.picture' } }, // 조회한 정보 내보내는 object
]);
```

- 알람 type을 추가하는 경우, `$project`에 추가하기만 하면 된다.

#### 예시

- example

```javascript
const id = 'b1';
// notice collection
{
  _id: ObjectId('ab1'),
  requester: 'a1',
  requested: 'b1',
  type: 'friend',
}
// user collection
[
  {
    _id: ObjectId('a1'),
    nickname: 'cat',
    picture: 'https://k.kakaocdn.net/image/cat',
  },
  {
    _id: ObjectId('a2'),
    nickname: 'penguin',
    picture: 'https://k.kakaocdn.net/image/penguin',
  }
]
```

- results

```javascript
[
  {
    nickname: 'cat',
    picture: 'https://k.kakaocdn.net/image/cat',
  },
];
```

### 친구 목록 보여주기

- MongoDB에서 User 식별은 DB 등록 시 자동으로 만들어지는 \_id: objectId()로 한다.
- user 정보에서 바뀌지 않는 것은 email 뿐이지만 개인정보를 담고 있기 때문에 \_id를 사용한다.
- 친구가 mongoDB에 저장될 때 아래와 같이 저장된다.

```javascript
// FriendSchema
{
  userId: string,
  friend: string,
}
```

- 따라서 친구 목록(닉네임, 프로필 사진)을 가져오기 위해서는 `userId`로 `friend Collection`에서 friend \_id를 조회한 후, `friend _id`로 `user Collection`에서 닉네임, 프로필 사진을 가져와야 한다.

#### `aggregate` 사용하여 구현

```javascript
const friends = await Friend.aggregate([
  { $match: { userId: id } }, // friends collection에서 userId: id 일치하는 정보 조회
  {
    $lookup: {
      // 다른 Collection에서 찾기
      from: 'users', // users Collection
      let: { userObjId: { $toObjectId: '$friend' } }, // $match로 조회한 정보 중에 friend를 ObjectId type으로 바꿔서 $userObjId로 저장
      pipeline: [{ $match: { $expr: { $eq: ['$_id', '$$userObjId'] } } }], // users Collection에서 _id와 $userObjId 일치하는 Document 조회
      as: 'user', // users에 찾은 정보를 $user로 저장
    },
  },
  { $unwind: '$user' }, // 찾은 정보가 배열로 저장되어 있는데 배열에서 꺼내기
  { $project: { _id: 0, nickname: '$user.nickname', picture: '$user.picture' } }, // 조회한 정보 내보내는 object
]);
```

### 퍼즐 방에서 친구 목록 보여주기

- 친구 목록을 보여주는 것과 일정 부분 동일하다.
- 단지 친구 목록에서 해당 친구가 지금 머무르는 퍼즐 방 페이지에 이미 초대되어 있는 지를 추가해 주어야 한다.
- `Schema`는 다음과 같다.

```javascript
// FriendSchema
{
  _id: ObjectId(),
  userId: string,
  friend: string,
}

// UserSchema
{
  _id: ObjectId(),
  nickname: string,
  picture: string,
}

// PuzzleSchema
{
  _id: ObjectId(),
  userId: ObjectId(),
  invitedUser: string[],
}
```

#### `aggregate` 사용하여 구현

```javascript
const friends = await Friend.aggregate([
  { $match: { userId: id } },
  {
    $lookup: {
      from: 'users',
      let: { userObjId: { $toObjectId: '$friend' } },
      pipeline: [{ $match: { $expr: { $eq: ['$_id', '$$userObjId'] } } }],
      as: 'user',
    },
  },
  { $unwind: '$user' },
  {
    $lookup: {
      from: 'puzzles',
      let: { puzzleObjId: { $toObjectId: puzzleId } },
      pipeline: [{ $match: { $expr: { $eq: ['$_id', '$$puzzleObjId'] } } }],
      as: 'puzzle',
    },
  },
  { $unwind: '$puzzle' },
  {
    $addFields: {
      userId: { $toString: '$user._id' },
    },
  },
  {
    $addFields: {
      isInvited: {
        $cond: [{ $in: ['$userId', '$puzzle.invitedUser'] }, true, false],
      },
    },
  },
  {
    $project: {
      _id: 0,
      nickname: '$user.nickname',
      picture: '$user.picture',
      isInvited: '$isInvited',
    },
  },
]);
```

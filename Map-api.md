# Map
Resource | GET | POST | PATCH | DELETE | 
--- | --- | --- | --- | --- |
/map/ | 지도 리스트 | 지도 생성 | - | - |
/map/{mapId} | 해당 지도 세부정보 | - | 해당 지도 정보 수정 | 해당 지도 삭제 |

## Map 생성
### 요청 주소
`/api/map/`

### method
POST

### body

- `name: 카페지도`
- `description: 서울 조명이 좋은 카페 리스트`
- `is_private: true or false`

### 반환
생성된 map 객체를 반환한다. 

- author(pk, username, profile image)
- name
- description

## Map 리스트 조회

### 요청 주소
`/api/map/`

### method
GET

### 반환
map list 반환

- author
- name(지도 이름)
- description(지도 설명)

## Map 세부정보 조회

### 요청 주소
`/api/map/{mapID}`

### method
GET

### 반환

- author
- name(지도 이름)
- description(지도 설명)
- pin(pk, author, name, place, map, pin_color)


## Map 수정

### 요청 주소
`/api/map/{mapId}`

### method
PATCH

### body
**optional**

- name
- description

### 반환
수정된 map 반환


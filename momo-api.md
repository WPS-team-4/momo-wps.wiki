# API

Resource | GET | POST | PATCH | DELETE | 
--- | --- | --- | --- | --- |
/api/search/ | 장소 검색 | - | - | - |
/api/search-main/ | 지도 검색 | - | - | - |
/map/ | 지도 리스트 | 지도 생성 | - | - |
/map/{mapId} | 해당 지도 세부정보 | - | 해당 지도 정보 수정 | 해당 지도 삭제 |
/place/ | 장소 리스트 | 장소 생성 | - | - |
/place/{placeId} | 해당 장소 세부정보 | - | 해당 장소 정보 수정 | 해당 장소 삭제 |
/pin/ | 핀 리스트 | 핀 생성 | - | - |
/pin/{pinId} | 해당 핀 세부정보 | - | 해당 핀 정보 수정 | 해당 핀 삭제 |

# Search Place
Resource | GET |
--- | --- |
/api/search/ | 장소 검색 |

### 요청주소
`/api/search/`

### method
GET

### body
**optional(두 형식 중 하나를 받는다)**

1. 위도/경도
`lat: 37.605436`  
`lng: 127.477265`
지오코딩으로 `lat, lng`를 주소로 변환하여 Google api Text Search / 주소값 string으로 DB에서 Search

2. 키워드
`keyword: 신사동 카페`

Google api Text Search / `keyword` string으로 DB에서 Search

### 반환
장소 검색 결과를 반환한다. 

- placeId(google place_id)
- 장소명
- 주소
- lat
- lng

# Search Map and User
Resource | GET |
--- | --- |
/api/search-main/ | 지도 검색 |

### 요청 주소
`/api/search-main/`

### method
GET

### body

- `keyword: 신사동 카페`   
`keyword` string으로 Map 테이블 name, description 필드에서 조회 / User테이블 username 필드에서 조회

### 반환
1. 검색에 일치하는 map 반환

- author
- name(지도 이름)
- description(지도 설명)

2. 검색에 일치하는 user 반환

- username
- profile_image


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


# Place
Resource | GET | POST | PATCH | DELETE | 
--- | --- | --- | --- | --- |
/place/ | 장소 리스트 | 장소 생성 | - | - |
/place/{placeId} | 해당 장소 세부정보 | - | 해당 장소 정보 수정 | 해당 장소 삭제 |

## 장소 등록
### 요청 주소
`/api/place/`

### method
POST

### body


### 반환
생성된 장소 반환

## 장소 조회
### 요청 주소
`/api/place/`

### method
GET

### 반환
장소 리스트 반환






# Pin
Resource | GET | POST | PATCH | DELETE | 
--- | --- | --- | --- | --- |
/pin/ | 핀 리스트 | 핀 생성 | - | - |
/pin/{pinId} | 해당 핀 세부정보 | - | 해당 핀 정보 수정 | 해당 핀 삭제 |

## Pin 리스트 조회
### 요청 주소
`/api/pin/`

### method
GET

### 반환

- pk 
- author
- name(pin name)
- place
- map
- pin_color


## Pin 생성
### 1. keyword 검색을 통한 Pin 생성
### 2. 지도 마킹을 통한 Pin 생성

### 요청 주소
`/api/pin/`

### method
POST

### 반환
- pk 
- author
- name(pin name)
- place
- map
- pin_color

# Search Place
Resource | GET |
--- | --- |
/api/search/ | 장소 검색 |

## 장소 검색
### 요청주소
`/api/search/`

### method
GET

### parameters
**optional(두 파라미터 중 하나를 받는다)**

1. `lat, lng`    
지오코딩으로 위도 경도값을 주소로 변환하여 Google api Text Search / 주소값 string으로 DB에서 Search
2. `keyword`    
Google api Text Search / keyword string으로 DB에서 Search

### 반환
장소 검색 결과를 반환한다. 

- placeId(google place_id)
- 장소명
- 주소
- lat
- lng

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

### parameters

- name(지도 이름)
- description(지도 설명)

### 반환

생성된 map 객체를 반환한다. 

- author(pk, username, profile image)
- name
- description

## Map 조회

### 요청 주소
`/api/map/{mapID}`

### 반환

- author
- name(지도 이름)
- description(지도 설명)
- pin(해당 지도에 있는 pin)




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


# Pin
Resource | GET | POST | PATCH | DELETE | 
--- | --- | --- | --- | --- |
/pin/ | 핀 리스트 | 핀 생성 | - | - |
/pin/{pinId} | 해당 핀 세부정보 | - | 해당 핀 정보 수정 | 해당 핀 삭제 |

## Pin 생성
### 1. keyword 검색을 통한 Pin 생성
### 2. 지도 마킹을 통한 Pin 생성
### 요청 주소
`/api/pin/`

### method
POST

### 반환



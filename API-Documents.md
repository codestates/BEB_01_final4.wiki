## API 개요
|카테고리|작성자|작업 상태|type|path|설명|
|------|---|---|---|---|---|
| 사용자 | 이민정 |  | `POST` | `/users` | 내 정보 생성(닉네임, 프로필URI, 메일주소 등) |
| 사용자 | 이민정 |  | `GET` | `/users/<id>` | 마이 페이지 |
| 사용자 | 이민정 |  | `POST` | `/users/<id>` | 내 정보 수정 |
| 사용자 | 이민정 |  | `GET` | `/users/<id>/collections` | 내 보유 컬랙션 |
| 사용자 | 이민정 |  | `GET` | `/users/<id>/assets` | 내 보유 NFTs |
| metadata | 박지헌 | 완료 | `GET` | `/metadata/collection/<id>` | 컬랙션 URI |
| metadata | 박지헌 | 완료 | `GET` | `/metadata/nft/<id>` | NFT URI |
| metadata | 박지헌 |  | `POST` | `/metadata/collection/<id>` | 컬랙션 metadata 수정 |
| metadata | 박지헌 |  | `POST` | `/metadata/nft/<id>` | NFT metadata 수정 |
| explore | 이민정 | 진행 중 | `GET` | `/explore/collections` | 컬랙션 검색 창 |
| collections | 이민정 | 진행 중 | `GET` | `/collections` | 컬랙션 리스트 |
| collections | 박지헌 | 진행 중 | `GET` | `/collections/<collection>` | 컬랙션 1개 상세 (+ 소속 NFTs) |
| collections | 박지헌 | 진행 중 | `POST` | `/collections` | 컬랙션 생성 (metadata 정보 회신) |
| collections | 박지헌 | 진행 중 | `POST` | `/collections/<collection>` | 컬랙션 생성 후 CA |
| NFT | 이민정 |  | `GET` | `/assets` | NFTs 리스트 |
| NFT | 박지헌 | 진행 중 | `POST` | `/assets` | NFTs 생성 (메타데이터 정보 회신) |
| NFT | 이민정 | 진행 중 | `GET` | `/assets/<collection>/<id>` | NFT 1개 상세 |

## API Documents
TBD
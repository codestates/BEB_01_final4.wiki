## API 개요
|카테고리|작성자|작업 상태|type|path|설명|검증 완료?|
|------|---|---|---|---|---|---|
| 사용자 | 민정 | 완료 | `POST` | `/users` | 내 정보 생성(닉네임, 프로필URI, 메일주소 등) | |
| 사용자 | 민정 | 완료 | `GET` | `/users/<id>` | 마이 페이지 | |
| 사용자 | 민정 | 완료 | `POST` | `/users/<id>` | 내 정보 수정 | |
| 사용자 | 민정 | 완료 | `GET` | `/users/<id>/collections` | 내 보유 컬랙션 | |
| 사용자 | 민정 | 완료 | `GET` | `/users/<id>/assets` | 내 보유 NFTs | |
| metadata | 지헌 | 완료 | `GET` | `/metadata/collection/<id>` | 컬랙션 URI | |
| metadata | 지헌 | 완료 | `POST` | `/metadata/collection/<id>` | 컬랙션 metadata 수정 | |
| metadata | 지헌 | 완료 | `GET` | `/metadata/nft/<id>` | NFT URI | |
| metadata | 지헌 | 완료 | `POST` | `/metadata/nft/<id>` | NFT metadata 수정 | |
| collections | 민정 | 완료 | `GET` | `/collections` | 컬랙션 리스트 | |
| search | 지헌 | 완료 | `GET` | `/collections?search=` | 컬랙션 검색 | |
| search | 지헌 | 완료 | `GET` | `/collections?searchname=` | 검색 창 관련 검색어 | |
| collections | 지헌 | 완료 | `POST` | `/collections` | 컬랙션 생성 (metadata 정보 회신) | |
| collections | 지헌 | 완료 | `GET` | `/collections/<collection>` | 컬랙션 1개 상세 (+ 소속 NFTs) | |
| collections | 지헌 | 완료 | `POST` | `/collections/<collection>` | 컬랙션 생성 후 CA | |
| NFT | 민정 | 완료 | `GET` | `/assets` | NFTs 리스트 | |
| NFT | 지헌 | 완료 | `POST` | `/assets` | NFTs 생성 (메타데이터 정보 회신) | |
| NFT | 민정 | 완료 | `GET` | `/assets/<collection>/<id>` | NFT 1개 상세 | |

## API Documents
  
**내 정보 생성 (Crate user**
----
  Returns json data about a single user.

* **URL**

  /users/:id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 12, name : "Michael Bloom" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
  
**예시 (Show User)**
----
  Returns json data about a single user.

* **URL**

  /users/:id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 12, name : "Michael Bloom" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
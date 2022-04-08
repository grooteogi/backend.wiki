- API 서버 상에서 필요하지만 노출되서는 안되는 환경변수는 해당 파일에 저장한다.
- 해당 파일은 깃 이그노어로 깃헙에 올라오지 않도록 막아두었다.
- 따라서 수동적으로 해당 경로에 파일을 생성해주어야 한다.

## local 환경

docker-compose.local.yml을 실행하면 알아서 해당 api.env를 불러오기 때문에 설정할 것은 따로 없다.

## dev 환경

![env 플러그인](https://user-images.githubusercontent.com/44942700/162367143-8c1d59d3-b850-4ae5-ab9c-fcb3337a0035.png)

우선 `EnvFile`이라는 플러그인을 검색해서 설치한다.

![구성편집](https://user-images.githubusercontent.com/44942700/162367258-ea636fc3-cc3e-4e72-8f6f-5612136975f3.png)
 
`Application` 구성편집을 누른다.

![EnvFile 설정](https://user-images.githubusercontent.com/44942700/162367309-fcf75950-a3cd-48f0-b1b4-52b4dcc2c8b1.png)

EnvFile `체크박스`를 클릭하고 아래 `+` 버튼을 눌러 `api.env`를 설정한다.

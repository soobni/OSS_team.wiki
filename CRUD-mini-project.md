Welcome to the CRUD mini-project wiki!

* 역할 및 함수의 기능

int createProduct(Product *p,int ccount); //제품을 추가하는 함수

void readProduct(Product p); //하나의 제품을 출력하는 함수

int deleteProduct(Product *p); //제품을 삭제하는 함수 

int updateProduct(Product *p,int ccount); //제품을 수정하는 함수

int selectMenu();

void listProduct(Product *p,int count); //전체 제품의 리스트를 출력하는 함수

void saveData(Product *p, int count); //등록된 제품 리스트를 파일에 저장

void searchName(Product *p, int count); //파일 속의 이름을 찾는 함수

void searchColor(Product *p,int count); //제품의 색깔을 찾는 함수

void PersonalColor(Product *p); //자신의 퍼스널 컬러에 맞는 화장품을 보여주는 함수

int selectDataNo(Product *p, int count); //제품의 번호를 선택하는 함수

int loadData(Product *p); // 파일을 불러오는 함수

void rankingProduct(Product *p); //제품을 별점순대로 보여주는 함수

void eventPoduct(Product *p,int count); //이벤트하는 제품들을 보여주는 함수

int selectColor(Product *p, int colorNo); // 제품의 색을 선택하는 함수

typedef struct {

	char name[100]; //화장품 이름
	int weight; //화장품 무게
	int price; //화장품 가격
	int star; //화장품 별점
	int color; //화장품 색깔
	int pcolor; //퍼스널컬러  
	int event; //이벤트중인 화장품  
	char fcolor[100]; // color파일에 있는 색

  
} Product;


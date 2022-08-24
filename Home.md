Welcome to the springboot-restapi-market wiki!  
Spring Boot를 이용하여 상품 거래 API 구현  (2022.05 - )  
***

# 01 소개
프로젝트 구현을 통해 단위테스트, REST API, Spring Security 등에 대해 학습하고 실습 역량을 기르는 것이 목표입니다.  
소스 코드의 버전 관리는 Git을 활용하였습니다.
* README  
프로젝트의 기술 스택, 개발 환경, 주요 기능을 확인 할 수 있습니다.
* Issues  
프로젝트 진행 중 개발 상의 이슈 및 추가 학습이 필요한 부분을 issue로 만들었습니다.
* Wiki  
README에 설명이 부족한 부분을 풀어 자세한 내용을 기록하였습니다.
# 02 기능 설명
## 로그인 기능
* Spring Security에서 제공하는 기능을 이용하여 비밀번호 암호화를 수행하였습니다.
* JWT를 이용하였습니다.
## 카테고리 기능
* 상위/하위 카테고리 구조로 되어있습니다.
### 계층 구조 전략
1. Entity 개요
   1. 상위 카테고리 컬럼이 있어야하며 그 id를 저장합니다.
      - 부모가 null 이라면 최상위 카테고리(root) 입니다.
   1. 쿼리를 이용해서 정렬된 값을 가져오고, 우선순위는 아래와 같습니다.
      1. 상위 카테고리가 null인 경우
      2. 상위 카테고리 id 오름차순 정렬
      3. 하위 카테고리 id 오름차순 정렬
2. 애플리케이션 개요
   1. NestedConvertHelper를 이용해서 엔티티를 dto 형태로 변환하고 계층화합니다.
      1. 필요한 필드
         1. List<entity> entity: 카테고리 엔티티 목록 (DB 결과 리스트)
         2. Function<E, D> toDto : 엔티티를 dto로 바꿔줄 Function
         3. Function<E, E> getParentCategory: 상위 카테고리를 가져오기 위한 Function
         4. Function<E, E> getId : 사용되는 카테고리 고유 값 가져오기 위한 Function
         5. Function<D, List<D>> getChildCategory : 상위 카테고리의 하위 카테고리들 가져오기 위한 Function
      2. 계층화를 위한 convert 메서드
         1. 오름차순으로 되어있는지 확인하기 -> 로직상 오름차순으로 되지 않으면 null 값이 들어갈 수 있어서 예외처리를 해줘야합니다.
         2. null이 아닌 경우 본격 계층화 하기
         3. 탐색된 카테고리를 담을 Map -> 여기에 없는 카테고리라면 null 값이 들어가기때문에 Exception처리 해줘야한다.

```
class NestedConvertHelper{
  // 3. - 1. 필요한 필드
  List<entity> entity;
  Function<E, D> toDto;
  Function<E, E> getParentCategory;
  Function<E, E> getId;
  Function<D, List<D>> getChildCategory;

  public List<D> convert(){ // 3. - 2. - 1.
    try {
      return convertImpl();
    } catch (NullPointException e{
      throw new Exception();
    }
  }

  // 3. - 2. - 2.
  public List<D> convertImpl(){
    Map<K, D> map = new HashMap<>();
    List<D> roots = new ArrayList<>();

    for(E e : entity){
      D dto = toDto(e);
      map.add(getKey(e), dto);
      if(hasParent(e)){
        E parent = getParentCategory(dto);
        K parentId = getId(parent);
        D parentDto = map.get(parent);
        getChildCategory(parentDto).add(dto);
      } else {
        roots.add(dto);
      }
    }
    return dto;
  }
}
```
## 게시글 등록 기능
* 이미지를 게시할 수 있어야합니다.
* 게시글 등록시 다양한 제약 조건이 존재합니다.
* 작성자 정보는 보안을 위해 저장된 정보를 토큰에서 가져옵니다.
### 이미지 게시 전략
1. 파일 업로드 모듈을 만듭니다.
2. FileUnits 이용합니다.
3. 캐시를 이용하여 속도를 개선한다. (ResourceHandlerRegistry)

### 게시글 등록시 제약 조건 전략
1. 어노테이션을 이용합니다.(@NotBlank, @NotNull 등)
2. 검증은 Valitor를 사용합니다.

### 작성자 정보 주입 전략
1. 정보를 토큰에서 가져오되, 자주 사용될 것이기에 AOP를 이용하여 어노테이션을 만들어줍니다.

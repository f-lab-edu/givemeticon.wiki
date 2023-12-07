# 개요
데이터를 삽입 후 Auto Increased 된 id를 가져와 응답하는 것을 생각했는데 계속해서 1을 응답하는 문제가 발생하였습니다. 
이를 해결하기 위해 MyBatis 문서를 찾아보았지만 원하는 정보를 얻지 못했습니다.(문서 설명이 친절하지 않았습니다.) 그래서 stackoverlfow와 다른 블로그들을 토대로 찾아보았습니다.

# mybatis에 insert 하면 1이 나오는 이유
MyBatis의 insert() 메서드가 항상 1을 반환하는 이유는 MyBatis의 일반적인 삽입 작업이 성공한 경우에 관례적으로 1이나 다른 성공 코드를 반환하기 때문입니다. 이는 데이터베이스 연동에서 삽입 작업이 성공적으로 이루어졌음을 나타내는 관례입니다. MyBatis는 insert의 return 값을 개발자에게 0 또는 1로 반환하여 작업이 성공했는지 여부를 확인할 수 있게 합니다. 따라서 데이터베이스의 Primary Key 값을 얻고자 할 때는 해당 키를 직접 가져오도록 구성할 수 있습니다.

# 해결 방법
## 첫번째 시도: SQL 매퍼에서의 INSERT 작업 구현 (실패)
<insert id="save" parameterType="User" useGeneratedKeys="true" keyProperty="id">
  INSERT INTO users (username, email, age)
  VALUES (#{username}, #{email}, #{age})
</insert>
SQL 매퍼에서의 INSERT 작업 구현
```

## 두번째 시도: SELECTKey를 사용한 자동 생성된 키(primary key) 처리 (실패)
```java
<insert id="save" parameterType="User">
  <selectKey keyProperty="id" order="AFTER" resultType="int">
    SELECT LAST_INSERT_ID()
  </selectKey>
  INSERT INTO users (username, email, age)
  VALUES (#{username}, #{email}, #{age})
</insert>
```

## 세 번째 시도: 생성되 객체의 id를 가져오기 (성공)
```java
public int signUp(SignUpRequest request) {
        checkUserValidity(request);
        String encryptedPassword = passwordEncoder.encode(request.getPassword());

        User user = request.toEntity(encryptedPassword);
				// 포인트 적립, 유저 Role 변경 등의 작업...
        userMapper.save(user);

        return user.getId();
    }
```

# 문제를 해결하고 나니 생긴 고민

## INSERT 작업의 반환 타입을 선택하는 것은 어떻게 하는 것이 좋을까요?

두 가지 상황을 가정해 보았습니다.
</br>
**단순한 회원가입으로 회원가입의 성공과 관련된 로직이 없을 때**
이런 경우 리턴 타입을 void로 해도 상관 없다고 생각한비다. 회원가입한 유저의 id를 사용할 필요가 없으면 굳이 id를 반환할 필요가 없기 때문입니다.
</br>

**데이터를 생성 한 후 추가적인 로직에 유저가 필요할 때**
</br>
예를 들어, 계좌를 생성하면 기존 유저가 갖고 있는 필드 account_id에 생성된 계좌 id를 넣어야 한다고 가정해보면,계좌를 생성하면서 자동 증가한 id를 유저의 account_id 필드 값에 넣어주어야 합니다. 이런 경우는 return type을 int 혹은 long 으로 해두어 가지고 와야 된다고 생각합니다.

즉, 이에 대한 결론은 없으며 요구사항에 맞게 선택해야 해야 되는 것이었습니다.


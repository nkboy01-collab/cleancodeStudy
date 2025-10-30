### 2.의도를 분명히 하라

```java
// 변경 전
Order o = orderRepository.findById(id);

// 변경 후
Order orderDetail = orderRepository.findById(orderId);// 변경 전
List<Order> l = orderRepository.findAllByCid(cid); 
// ❌ 'l', 'cid' → 의미 추측 필요

// 변경 후
List<Order> orderList = orderRepository.findAllByCustomerId(customerId); 
// ✅ 변수명과 파라미터명 모두 명확, 호출부에서 바로 의도 파악 가능

```

### 3.그릇된 정보와 혼동을 피하라

```java
// 변경 전 (오해: 리스트/여러개처럼 보임)
Optional<User> userInfoList = userRepository.findById(userId);

// 변경 후 (명확: 단일 객체)
Optional<User> userInfo = userRepository.findById(userId);
```

### 4.의미 있게 구분하고 일관된 어휘를 유지하라

```java
// 변경 전
userService.insertUserList(user);   // 'insert' : DB 삽입 느낌  
userService.addUserInfo(user);      // 'add' : 단순 추가처럼 보임 → 의미가 모호함

// 변경 후
userService.updateUserList(user);   // 'update' : 데이터 수정 의도를 명확히 표현
userService.updateUserInfo(user);   // 같은 동작이므로 같은 어휘 'update'로 통일
```

### 5.발음하기 쉽고 검색이 가능한 이름을 써라

```java
// 변경 전
void calcSal() { ... } // 'calcSal'은 'calculateSalary'를 추측해야 함

// 변경 후
void calculateSalary() { ... } // 발음 가능하고 검색에도 용이
```

### 6.인코딩과 불필요한 접두어를 피하라

```java// 변경 전
String m_strEmail = "kimsojeong102@gmail.com"; // 'm_str'은 멤버 변수+문자열 의미, 불필요한 정보

// 변경 후
String email = "kimsojeong102@gmail.com"; // 타입과 맥락으로 이미 충분히 알 수 있음
```

### 7.명사와 동사의 구분
```java// 변경 전
public class SendMail { ... }       // ❌ 클래스가 동사형
public void mailSender() { ... }    // ❌ 메서드가 명사형

// 변경 후
public class MailSender { ... }     // ✅ 클래스는 명사형
public void sendMail() { ... }      // ✅ 메서드는 동사형
```

### 8.맥락을 부여하고 불필요한 맥락은 제거하라
```java
// 변경 전
private String userEmail;
private String userPassword;

// 변경 후
class User {
    private String email;         // ✅ 클래스(User)로 맥락 제공 → 접두어 제거 가능
    private String password;
}

```

### 9.기발함보다 명료함을 택하라
```java// 변경 전
sendEmailToBossMan(emp);  // ❌ 'BossMan' 은 재미있지만 의미 불명확, 코드 유지보수 어려움

// 변경 후
sendEmailToManager(employee); // ✅ 명확한 역할과 대상 표시
```

### 10.해법 영역과 문제 영역의 균형
```java// 변경 전
public void handleData() { ... } 
// ❌ 'handleData'는 너무 일반적, 무엇을 어떻게 하는지 모호

// 변경 후
public void validateAndSaveOrder(Order order) { ... } 
// ✅ 문제 영역(Order 검증) + 해법(save) 모두 드러남
```





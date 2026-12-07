# Digital Wallet (Java)

Console e-wallet in plain Java: users register and log in, each owns a `Wallet`, and money can be transferred between users with a transaction history.

- `User`, `Wallet`, `Transaction` domain classes
- `UserService`: registration (rejects duplicates), authentication returning `Optional<User>`, lookup by username
- OOP, collections, `Optional`, exceptions

## Run
Open `DigitalWallet/` in IntelliJ IDEA (or any IDE) and run `Main`, or:
```bash
cd DigitalWallet/src && javac *.java && java Main
```

---
**VI:** Ví điện tử console bằng Java: đăng ký, đăng nhập, chuyển tiền giữa người dùng, lịch sử giao dịch.

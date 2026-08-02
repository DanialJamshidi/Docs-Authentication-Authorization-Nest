## 📚 آموزش کامل احراز هویت در NestJS (قدم به قدم)

---

### 🗂️ ساختار نهایی پروژه

```
src/
├── auth/
│   ├── dto/
│   │   ├── login.dto.ts
│   │   └── register.dto.ts
│   ├── guards/
│   │   ├── local-auth.guard.ts
│   │   └── jwt-auth.guard.ts
│   ├── strategies/
│   │   ├── local.strategy.ts
│   │   └── jwt.strategy.ts
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── auth.module.ts
│   └── auth.guard.ts (اختیاری)
├── users/
│   ├── users.service.ts
│   └── users.module.ts
├── prisma/
│   ├── prisma.service.ts
│   └── prisma.module.ts
└── app.controller.ts
```

---

## مرحله 1: نصب پکیج‌های مورد نیاز

```bash
npm install @nestjs/jwt @nestjs/passport passport passport-jwt bcrypt
npm install -D @types/passport @types/passport-jwt @types/bcrypt
```

---

## مرحله 2: ایجاد DTOها (Data Transfer Objects)

### 📄 `src/auth/dto/register.dto.ts`

```typescript
import { IsEmail, IsNotEmpty, IsString, MinLength } from "class-validator";

export class RegisterDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsEmail()
  @IsNotEmpty()
  email: string;

  @IsString()
  @IsNotEmpty()
  @MinLength(6, { message: 'Password must be at least 6 characters' })
  password: string;
}
```

### 📄 `src/auth/dto/login.dto.ts`

```typescript
import { IsEmail, IsNotEmpty, IsString } from "class-validator";

export class LoginDto {
  @IsEmail()
  @IsNotEmpty()
  email: string;

  @IsString()
  @IsNotEmpty()
  password: string;
}
```

---

## مرحله 3: ایجاد سرویس کاربران (Users Service)

### 📄 `src/users/users.service.ts`

```typescript
import { Injectable } from "@nestjs/common";
import { PrismaService } from "../prisma/prisma.service";
import { RegisterDto } from "src/auth/dto/register.dto";

@Injectable()
export class UsersService {
  constructor(private prisma: PrismaService) {}

  // پیدا کردن کاربر با ایمیل
  async findByEmail(email: string) {
    return this.prisma.user.findUnique({
      where: { email },
    });
  }

  // پیدا کردن کاربر با ID
  async findById(id: number) {
    return this.prisma.user.findUnique({
      where: { id },
      select: {
        id: true,
        name: true,
        email: true,
        // password را انتخاب نمی‌کنیم
      },
    });
  }

  // ایجاد کاربر جدید
  async create(data: RegisterDto) {
    return this.prisma.user.create({
      data,
      select: {
        id: true,
        name: true,
        email: true,
      },
    });
  }
}
```

### 📄 `src/users/users.module.ts`

```typescript
import { Module } from "@nestjs/common";
import { UsersService } from "./users.service";

@Module({
  providers: [UsersService],
  exports: [UsersService], // مهم: برای استفاده در AuthModule
})
export class UsersModule {}
```

---

## مرحله 4: ایجاد استراتژی‌های احراز هویت

### 📄 `src/auth/strategies/local.strategy.ts` (برای لاگین)

```typescript
import { Injectable, UnauthorizedException } from "@nestjs/common";
import { PassportStrategy } from "@nestjs/passport";
import { Strategy } from "passport-local";
import { UsersService } from "../../users/users.service";
import * as bcrypt from "bcrypt";

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
  constructor(private usersService: UsersService) {
    super({
      usernameField: "email", // استفاده از email به جای username
    });
  }

  async validate(email: string, password: string) {
    // 1. پیدا کردن کاربر با ایمیل
    const user = await this.usersService.findByEmail(email);

    if (!user) {
      throw new UnauthorizedException("Email or password is incorrect");
    }

    // 2. بررسی رمز عبور
    const passwordMatch = await bcrypt.compare(password, user.password);

    if (!passwordMatch) {
      throw new UnauthorizedException("Email or password is incorrect");
    }

    // 3. برگرداندن اطلاعات کاربر (بدون رمز عبور)
    const { password: _, ...result } = user;
    return result;
  }
}
```

### 📄 `src/auth/strategies/jwt.strategy.ts` (برای اعتبارسنجی توکن)

```typescript
import { Injectable, UnauthorizedException } from "@nestjs/common";
import { PassportStrategy } from "@nestjs/passport";
import { ExtractJwt, Strategy } from "passport-jwt";
import { UsersService } from "../../users/users.service";

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private usersService: UsersService) {
    super({
      // استخراج توکن از هدر Authorization: Bearer <token>
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      // اگر توکن منقضی شده باشد، خطا می‌دهد
      ignoreExpiration: false,
      // کلید مخفی برای بررسی توکن
      secretOrKey: process.env.JWT_SECRET || "mysecretkey",
    });
  }

  async validate(payload: any) {
    // payload شامل اطلاعاتی است که در زمان ساخت توکن ذخیره شده
    // مثلاً: { sub: 1, email: 'test@example.com', name: 'Test' }
    
    const user = await this.usersService.findById(payload.sub);
    
    if (!user) {
      throw new UnauthorizedException('User not found');
    }
    
    // این اطلاعات به req.user اضافه می‌شود
    return user;
  }
}
```

---

## مرحله 5: ایجاد Guardها

### 📄 `src/auth/guards/local-auth.guard.ts` (برای لاگین)

```typescript
import { Injectable } from "@nestjs/common";
import { AuthGuard } from "@nestjs/passport";

@Injectable()
export class LocalAuthGuard extends AuthGuard("local") {}
```

### 📄 `src/auth/guards/jwt-auth.guard.ts` (برای محافظت از مسیرها)

```typescript
import { Injectable } from "@nestjs/common";
import { AuthGuard } from "@nestjs/passport";

@Injectable()
export class JwtAuthGuard extends AuthGuard("jwt") {}
```

---

## مرحله 6: ایجاد Auth Service

### 📄 `src/auth/auth.service.ts`

```typescript
import {
  ConflictException,
  Injectable,
  UnauthorizedException,
} from "@nestjs/common";
import { JwtService } from "@nestjs/jwt";
import { UsersService } from "../users/users.service";
import * as bcrypt from "bcrypt";
import { RegisterDto } from "./dto/register.dto";
import { LoginDto } from "./dto/login.dto";

@Injectable()
export class AuthService {
  constructor(
    private usersService: UsersService,
    private jwtService: JwtService,
  ) {}

  // ============= ثبت نام =============
  async register(data: RegisterDto) {
    // 1. بررسی وجود کاربر
    const existingUser = await this.usersService.findByEmail(data.email);
    if (existingUser) {
      throw new ConflictException("Email already exists");
    }

    // 2. هش کردن رمز عبور
    const hashedPassword = await bcrypt.hash(data.password, 10);

    // 3. ایجاد کاربر
    const user = await this.usersService.create({
      name: data.name,
      email: data.email,
      password: hashedPassword,
    });

    return {
      message: "User registered successfully",
      user,
    };
  }

  // ============= لاگین =============
  async login(loginDto: LoginDto) {
    const { email, password } = loginDto;

    // 1. پیدا کردن کاربر
    const user = await this.usersService.findByEmail(email);
    if (!user) {
      throw new UnauthorizedException("Email or password is incorrect");
    }

    // 2. بررسی رمز عبور
    const passwordMatch = await bcrypt.compare(password, user.password);
    if (!passwordMatch) {
      throw new UnauthorizedException("Email or password is incorrect");
    }

    // 3. ایجاد payload برای JWT
    const payload = {
      sub: user.id,
      email: user.email,
      name: user.name,
    };

    // 4. تولید توکن
    const access_token = this.jwtService.sign(payload);

    return {
      message: "Login successful",
      access_token,
      user: {
        id: user.id,
        name: user.name,
        email: user.email,
      },
    };
  }

  // ============= دریافت اطلاعات کاربر =============
  async getProfile(userId: number) {
    const user = await this.usersService.findById(userId);
    if (!user) {
      throw new UnauthorizedException("User not found");
    }
    return user;
  }
}
```

---

## مرحله 7: ایجاد Auth Controller

### 📄 `src/auth/auth.controller.ts`

```typescript
import {
  Controller,
  Post,
  Body,
  UseGuards,
  Request,
  Get,
} from "@nestjs/common";
import { AuthService } from "./auth.service";
import { RegisterDto } from "./dto/register.dto";
import { LoginDto } from "./dto/login.dto";
import { LocalAuthGuard } from "./guards/local-auth.guard";
import { JwtAuthGuard } from "./guards/jwt-auth.guard";

@Controller("auth")
export class AuthController {
  constructor(private authService: AuthService) {}

  // ============= ثبت نام =============
  @Post("register")
  async register(@Body() body: RegisterDto) {
    return this.authService.register(body);
  }

  // ============= لاگین =============
  @Post("login")
  @UseGuards(LocalAuthGuard) // ابتدا LocalStrategy اجرا می‌شود
  async login(@Body() loginDto: LoginDto) {
    // LocalStrategy کاربر را بررسی می‌کند
    // اگر درست بود، اینجا اجرا می‌شود
    return this.authService.login(loginDto);
  }

  // ============= دریافت پروفایل (مسیر محافظت شده) =============
  @Get("profile")
  @UseGuards(JwtAuthGuard) // نیاز به توکن معتبر دارد
  async getProfile(@Request() req) {
    // req.user از JwtStrategy می‌آید
    return this.authService.getProfile(req.user.id);
  }

  // ============= خروج =============
  @Post("logout")
  @UseGuards(JwtAuthGuard)
  async logout(@Request() req) {
    // در JWT، خروج در سمت کلاینت انجام می‌شود
    // اما می‌توانیم توکن را در لیست سیاه قرار دهیم
    return {
      message: "Logout successful",
      // توجه: باید توکن را در کلاینت حذف کنید
    };
  }
}
```

---

## مرحله 8: ایجاد Auth Module

### 📄 `src/auth/auth.module.ts`

```typescript
import { Module } from "@nestjs/common";
import { JwtModule } from "@nestjs/jwt";
import { PassportModule } from "@nestjs/passport";
import { UsersModule } from "../users/users.module";
import { AuthController } from "./auth.controller";
import { AuthService } from "./auth.service";
import { LocalStrategy } from "./strategies/local.strategy";
import { JwtStrategy } from "./strategies/jwt.strategy";

@Module({
  imports: [
    UsersModule, // برای استفاده از UsersService
    PassportModule, // برای استراتژی‌های passport
    JwtModule.register({
      secret: process.env.JWT_SECRET || "mysecretkey",
      signOptions: {
        expiresIn: "1d", // توکن به مدت 1 روز معتبر است
      },
    }),
  ],
  controllers: [AuthController],
  providers: [
    AuthService,
    LocalStrategy, // استراتژی لاگین
    JwtStrategy, // استراتژی اعتبارسنجی توکن
  ],
  exports: [AuthService, JwtModule],
})
export class AuthModule {}
```

---

## مرحله 9: تنظیم App Module

### 📄 `src/app.module.ts`

```typescript
import { Module } from "@nestjs/common";
import { AppController } from "./app.controller";
import { AppService } from "./app.service";
import { UsersModule } from "./users/users.module";
import { PrismaModule } from "./prisma/prisma.module";
import { AuthModule } from "./auth/auth.module";

@Module({
  imports: [
    PrismaModule, // در دسترس همه
    AuthModule,
    UsersModule,
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

---

## مرحله 10: ایجاد App Controller با مسیرهای محافظت شده

### 📄 `src/app.controller.ts`

```typescript
import { Controller, Get, UseGuards } from "@nestjs/common";
import { AppService } from "./app.service";
import { JwtAuthGuard } from "./auth/guards/jwt-auth.guard";

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  // مسیر عمومی
  @Get()
  getHello(): string {
    return this.appService.getHello();
  }

  // مسیر محافظت شده با JWT
  @Get("profile")
  @UseGuards(JwtAuthGuard)
  profile() {
    return {
      message: "This is private data",
      data: "Only authenticated users can see this",
    };
  }
}
```

---

## مرحله 11: تنظیم فایل Environment

### 📄 `.env`

```env
DATABASE_URL="postgresql://user:password@localhost:5432/mydb"
JWT_SECRET="your-super-secret-key-change-this-in-production"
PORT=3000
```

---

## مرحله 12: تست با Postman

### 1. ثبت نام کاربر

```http
POST http://localhost:3000/auth/register
Content-Type: application/json

{
    "name": "Ali Reza",
    "email": "ali@example.com",
    "password": "123456"
}
```

**پاسخ موفق:**
```json
{
    "message": "User registered successfully",
    "user": {
        "id": 1,
        "name": "Ali Reza",
        "email": "ali@example.com"
    }
}
```

### 2. لاگین کاربر

```http
POST http://localhost:3000/auth/login
Content-Type: application/json

{
    "email": "ali@example.com",
    "password": "123456"
}
```

**پاسخ موفق:**
```json
{
    "message": "Login successful",
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
        "id": 1,
        "name": "Ali Reza",
        "email": "ali@example.com"
    }
}
```

### 3. دریافت پروفایل (مسیر محافظت شده)

```http
GET http://localhost:3000/auth/profile
Authorization: Bearer <YOUR_ACCESS_TOKEN>
```

**پاسخ موفق:**
```json
{
    "id": 1,
    "name": "Ali Reza",
    "email": "ali@example.com"
}
```

### 4. دسترسی به مسیر محافظت شده در AppController

```http
GET http://localhost:3000/profile
Authorization: Bearer <YOUR_ACCESS_TOKEN>
```

**پاسخ موفق:**
```json
{
    "message": "This is private data",
    "data": "Only authenticated users can see this"
}
```

---

## مرحله 13: استفاده در JavaScript خالص (کلاینت)

### 📄 `index.html`

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سیستم احراز هویت</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            max-width: 500px;
            margin: 50px auto;
            padding: 20px;
            background: #f5f5f5;
        }
        .container {
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        h2 {
            color: #333;
            border-bottom: 2px solid #4CAF50;
            padding-bottom: 10px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #555;
        }
        input {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            box-sizing: border-box;
        }
        button {
            width: 100%;
            padding: 12px;
            background: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
            margin-top: 10px;
        }
        button:hover {
            background: #45a049;
        }
        .error {
            color: #f44336;
            background: #ffebee;
            padding: 10px;
            border-radius: 5px;
            margin: 10px 0;
        }
        .success {
            color: #4CAF50;
            background: #e8f5e9;
            padding: 10px;
            border-radius: 5px;
            margin: 10px 0;
        }
        .profile-info {
            background: #e3f2fd;
            padding: 15px;
            border-radius: 5px;
            margin: 10px 0;
        }
        .hidden {
            display: none;
        }
        .btn-danger {
            background: #f44336;
        }
        .btn-danger:hover {
            background: #d32f2f;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🔐 سیستم احراز هویت</h1>
        
        <!-- پیام‌ها -->
        <div id="message"></div>

        <!-- فرم ثبت نام -->
        <div id="registerForm">
            <h2>📝 ثبت نام</h2>
            <div class="form-group">
                <label>نام کامل:</label>
                <input type="text" id="regName" placeholder="نام خود را وارد کنید">
            </div>
            <div class="form-group">
                <label>ایمیل:</label>
                <input type="email" id="regEmail" placeholder="ایمیل خود را وارد کنید">
            </div>
            <div class="form-group">
                <label>رمز عبور:</label>
                <input type="password" id="regPassword" placeholder="رمز عبور (حداقل 6 کاراکتر)">
            </div>
            <button onclick="register()">ثبت نام</button>
            <p style="text-align:center;margin-top:10px;">
                قبلاً ثبت نام کرده‌اید؟ 
                <a href="#" onclick="showLogin()">وارد شوید</a>
            </p>
        </div>

        <!-- فرم لاگین -->
        <div id="loginForm" class="hidden">
            <h2>🔑 ورود</h2>
            <div class="form-group">
                <label>ایمیل:</label>
                <input type="email" id="loginEmail" placeholder="ایمیل خود را وارد کنید">
            </div>
            <div class="form-group">
                <label>رمز عبور:</label>
                <input type="password" id="loginPassword" placeholder="رمز عبور خود را وارد کنید">
            </div>
            <button onclick="login()">ورود</button>
            <p style="text-align:center;margin-top:10px;">
                حساب کاربری ندارید؟ 
                <a href="#" onclick="showRegister()">ثبت نام کنید</a>
            </p>
        </div>

        <!-- پروفایل کاربر -->
        <div id="profileSection" class="hidden">
            <h2>👤 پروفایل کاربر</h2>
            <div id="profileData" class="profile-info">
                <p>در حال بارگذاری...</p>
            </div>
            <button onclick="getProfile()">🔄 بروزرسانی پروفایل</button>
            <button class="btn-danger" onclick="logout()">🚪 خروج</button>
        </div>
    </div>

    <script>
        const API_URL = 'http://localhost:3000/auth';
        let token = localStorage.getItem('token');

        // ============= توابع کمکی =============
        function showMessage(text, isError = false) {
            const msg = document.getElementById('message');
            msg.textContent = text;
            msg.className = isError ? 'error' : 'success';
            setTimeout(() => {
                msg.textContent = '';
                msg.className = '';
            }, 5000);
        }

        function showLogin() {
            document.getElementById('registerForm').classList.add('hidden');
            document.getElementById('loginForm').classList.remove('hidden');
            document.getElementById('profileSection').classList.add('hidden');
        }

        function showRegister() {
            document.getElementById('registerForm').classList.remove('hidden');
            document.getElementById('loginForm').classList.add('hidden');
            document.getElementById('profileSection').classList.add('hidden');
        }

        function showProfile() {
            document.getElementById('registerForm').classList.add('hidden');
            document.getElementById('loginForm').classList.add('hidden');
            document.getElementById('profileSection').classList.remove('hidden');
        }

        // ============= ثبت نام =============
        async function register() {
            const name = document.getElementById('regName').value;
            const email = document.getElementById('regEmail').value;
            const password = document.getElementById('regPassword').value;

            if (!name || !email || !password) {
                showMessage('لطفاً تمام فیلدها را پر کنید', true);
                return;
            }

            try {
                const response = await fetch(`${API_URL}/register`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ name, email, password })
                });

                const data = await response.json();
                if (response.ok) {
                    showMessage('✅ ثبت نام با موفقیت انجام شد! حالا وارد شوید.');
                    document.getElementById('regName').value = '';
                    document.getElementById('regEmail').value = '';
                    document.getElementById('regPassword').value = '';
                    showLogin();
                } else {
                    showMessage(data.message || 'خطا در ثبت نام', true);
                }
            } catch (error) {
                showMessage('خطا در ارتباط با سرور', true);
            }
        }

        // ============= لاگین =============
        async function login() {
            const email = document.getElementById('loginEmail').value;
            const password = document.getElementById('loginPassword').value;

            if (!email || !password) {
                showMessage('لطفاً ایمیل و رمز عبور را وارد کنید', true);
                return;
            }

            try {
                const response = await fetch(`${API_URL}/login`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ email, password })
                });

                const data = await response.json();
                if (response.ok) {
                    token = data.access_token;
                    localStorage.setItem('token', token);
                    showMessage('✅ ورود با موفقیت انجام شد!');
                    document.getElementById('loginEmail').value = '';
                    document.getElementById('loginPassword').value = '';
                    showProfile();
                    await getProfile();
                } else {
                    showMessage(data.message || 'ایمیل یا رمز عبور اشتباه است', true);
                }
            } catch (error) {
                showMessage('خطا در ارتباط با سرور', true);
            }
        }

        // ============= دریافت پروفایل =============
        async function getProfile() {
            if (!token) {
                showMessage('لطفاً ابتدا وارد شوید', true);
                showLogin();
                return;
            }

            try {
                const response = await fetch(`${API_URL}/profile`, {
                    method: 'GET',
                    headers: {
                        'Authorization': `Bearer ${token}`,
                        'Content-Type': 'application/json'
                    }
                });

                if (response.ok) {
                    const user = await response.json();
                    document.getElementById('profileData').innerHTML = `
                        <p><strong>🆔 شناسه:</strong> ${user.id}</p>
                        <p><strong>👤 نام:</strong> ${user.name}</p>
                        <p><strong>📧 ایمیل:</strong> ${user.email}</p>
                        <p><strong>✅ وضعیت:</strong> احراز هویت شده</p>
                    `;
                } else if (response.status === 401) {
                    showMessage('❌ توکن منقضی شده است. لطفاً مجدداً وارد شوید.', true);
                    logout();
                } else {
                    const data = await response.json();
                    showMessage(data.message || 'خطا در دریافت پروفایل', true);
                }
            } catch (error) {
                showMessage('خطا در ارتباط با سرور', true);
            }
        }

        // ============= خروج =============
        async function logout() {
            if (token) {
                try {
                    await fetch(`${API_URL}/logout`, {
                        method: 'POST',
                        headers: {
                            'Authorization': `Bearer ${token}`,
                        }
                    });
                } catch (error) {
                    console.error('خطا در خروج:', error);
                }
            }

            token = null;
            localStorage.removeItem('token');
            document.getElementById('profileData').innerHTML = '<p>شما خارج شده‌اید</p>';
            showLogin();
            showMessage('✅ خروج با موفقیت انجام شد');
        }

        // ============= بررسی توکن در localStorage =============
        window.onload = function() {
            if (token) {
                showProfile();
                getProfile();
            } else {
                showLogin();
            }
        };

        // ============= Event Listeners برای Enter =============
        document.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                if (!document.getElementById('loginForm').classList.contains('hidden')) {
                    login();
                } else if (!document.getElementById('registerForm').classList.contains('hidden')) {
                    register();
                }
            }
        });
    </script>
</body>
</html>
```

---

## 📊 جریان کامل احراز هویت

```
1. کاربر ثبت نام می‌کند
   └─> POST /auth/register
       └─> بررسی وجود کاربر
       └─> هش کردن رمز عبور
       └─> ذخیره در دیتابیس

2. کاربر لاگین می‌کند
   └─> POST /auth/login
       └─> LocalAuthGuard اجرا می‌شود
       └─> LocalStrategy اجرا می‌شود
           └─> پیدا کردن کاربر با ایمیل
           └─> مقایسه رمز عبور
           └─> برگرداندن user
       └─> AuthService.login اجرا می‌شود
           └─> تولید JWT توکن
           └─> برگرداندن توکن به کلاینت

3. کلاینت توکن را ذخیره می‌کند
   └─> localStorage.setItem('token', token)

4. کاربر به مسیر محافظت شده دسترسی دارد
   └─> GET /auth/profile
       └─> JwtAuthGuard اجرا می‌شود
       └─> JwtStrategy اجرا می‌شود
           └─> استخراج توکن از هدر
           └─> بررسی صحت توکن
           └─> پیدا کردن کاربر
           └─> برگرداندن user
       └─> اطلاعات کاربر برگردانده می‌شود

5. کاربر خروج می‌کند
   └─> POST /auth/logout
       └─> توکن از localStorage حذف می‌شود
```

---

## 🎯 نکات مهم امنیتی

1. **از `process.env` برای ذخیره secrets استفاده کنید**
2. **رمز عبور را همیشه با bcrypt هش کنید**
3. **از HTTPS در محیط تولید استفاده کنید**
4. **توکن را با زمان انقضای کوتاه تنظیم کنید**
5. **از Rate Limiting برای جلوگیری از حملات Brute Force استفاده کنید**
6. **اعتبارسنجی ورودی‌ها با class-validator**

---

## ✅ جمع‌بندی

شما الان یک سیستم کامل احراز هویت در NestJS دارید که شامل:

- ✅ ثبت نام کاربر
- ✅ لاگین با ایمیل و رمز عبور
- ✅ تولید JWT توکن
- ✅ اعتبارسنجی توکن
- ✅ محافظت از مسیرها
- ✅ دریافت پروفایل کاربر
- ✅ خروج کاربر
- ✅ کلاینت JavaScript کامل

## 📌설명

Nodemailer 라이브러리를 활용하여 이메일 발송기능을 구현하였습니다.

### 🎨이미지
<details>
<summary>이메일 발송 결과</summary>

![vxtEmail](https://github.com/MinjoonHK/vxt/assets/108560916/ba4830f4-2eec-4f42-a567-af8f2c9e826e)

</details>

#### 💻Code
<details>
<summary>mail.ts</summary>

```
import express, { Request, Response } from "express";
import { MailForm } from "../model/forms/mailform";
import { validate } from "class-validator";
import { sendEmail } from "../manager/mail.manager";

const mailRouter = express.Router();

mailRouter.post("/send", async (req: Request, res: Response) => {
  const { email, message } = req.body;
  let form = new MailForm();
  form.email = email;
  form.messeage = message;
  let error = await validate(form);
  if (error.length > 0) {
    res.status(400).json({
      success: false,
      error: "validation error",
      message: "입력값이 기대와 다릅니다.",
    });
    return;
  }
  const response = await sendEmail({ email, message });
  if (response) {
    res.status(200).json({
      success: true,
      message: "성공적으로 이메일을 보냈습니다",
    });
  } else {
    res.status(500).json({
      success: false,
      message: `${Date.now()} Internal Error Occured At sendEmail`,
    });
  }
});

export default mailRouter;

```
</details>

<details>
<summary>mail.manager</summary>

```
import nodemailer from "nodemailer";
import dotenv from "dotenv";
import fs from "fs";

dotenv.config();

const { email_service, email_user, email_pass, email_destination } =
  process.env;

const transporter = nodemailer.createTransport({
  service: email_service,
  auth: {
    user: email_user,
    pass: email_pass,
  },
});

export const sendEmail = async (props: any) => {
  let html = fs.readFileSync("./template/mailForm.html", "utf-8");
  Object.keys(props).forEach((key) => {
    html = html.replace(new RegExp(`{{${key}}}`, "g"), props[key]); //props를 {{}} 머스태시 문법으로 html 에 연결
  });
  const info = await transporter.sendMail({
    from: email_user, // sender address
    to: email_destination,
    subject: "vxtKorea 문의메일",
    html: html,
  });
  if (info) {
    return true;
  } else {
    return false;
  }
};
```

</details>

<details>
<summary>mailform.ts</summary>

```
import { IsEmail, IsString } from "class-validator";
export class MailForm {
  @IsEmail()
  email?: string;

  @IsString()
  messeage?: string;
}
```

</details>
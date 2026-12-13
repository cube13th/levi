<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>環保敲｜環保反應力測試</title>
  <style>
    :root {
      --forest: #173f35;
      --green: #1d7a5b;
      --mint: #bfe8d6;
      --cream: #f7f3e8;
      --orange: #ff9a62;
      --red: #dd5e56;
      --ink: #18312b;
      --white: #ffffff;
      --shadow: 0 18px 40px rgba(23, 63, 53, 0.15);
    }

    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      color: var(--ink);
      font-family: "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif;
      background:
        radial-gradient(circle at 10% 15%, rgba(255, 255, 255, 0.9) 0 7%, transparent 8%),
        radial-gradient(circle at 90% 80%, rgba(191, 232, 214, 0.8) 0 12%, transparent 13%),
        var(--cream);
      overflow-x: hidden;
    }

    button {
      font: inherit;
    }

    .page {
      width: min(1120px, calc(100% - 32px));
      margin: 0 auto;
      padding: 26px 0 42px;
    }

    /* 頁首品牌區 */
    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      margin-bottom: 24px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      font-weight: 900;
      letter-spacing: 0.08em;
    }

    .brand-mark {
      display: grid;
      width: 46px;
      height: 46px;
      place-items: center;
      border-radius: 50% 50% 46% 54%;
      color: var(--white);
      background: var(--green);
      box-shadow: 0 8px 18px rgba(29, 122, 91, 0.22);
      transform: rotate(-5deg);
    }

    .brand-mark span {
      font-size: 23px;
      transform: rotate(5deg);
    }

    .best-score {
      padding: 9px 15px;
      border: 1px solid rgba(23, 63, 53, 0.12);
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.66);
      font-size: 14px;
      font-weight: 700;
      backdrop-filter: blur(8px);

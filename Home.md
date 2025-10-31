Welcome to the alumed-roses wiki!
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ALUMED – Expertos en Aluminio y Cerramientos</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }
    body {
      font-family: 'Montserrat', sans-serif;
      color: #2E3A45;
      background-color: #fff;
      line-height: 1.6;
    }
    header {
      background-color: #fff;
      border-bottom: 2px solid #EAEAEA;
      padding: 1.2rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 100;
    }
    header h1 {
      color: #00788C;
      font-weight: 700;
      font-size: 1.5rem;
    }
    nav a {
      margin-left: 1.5rem;
      text-decoration: none;
      color: #2E3A45;
      font-weight: 500;
      transition: color 0.3s;
    }
    nav a:hover { color: #00788C; }

    section {
      padding: 4rem 10%;
    }
    #inicio {
      text-align: center;
      background: linear-gradient(to bottom, #ffffff, #f8f9fa);
      padding: 6rem 10%;
    }
    #inicio h2 {
      font-size: 2rem;
      color: #00788C;
      margin-bottom: 1rem;
    }
    #inicio p {
      font-size: 1.2rem;
      max-width: 600px;
      margin: 0 auto;
    }

    #servicios ul {
      list-style: none;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
      margin-top: 2rem;
    }
    #servicios li {
      background-color: #f8f9fa;
      padding: 1.5rem;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.05);
      text-align: center;
      font-weight: 500;
    }

    #galeria {
      text-align: center;
    }
    #galeria .placeholder {
      background-color: #EAEAEA;
      height: 200px;
      border-radius: 10px;
      display: inline-block;
      width: 280px;
      margin: 10px;
      line-height: 200px;
      color: #888;
    }

    #contacto {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-start;
      justify-content: space-between;
      gap: 2rem;
    }
    #contacto .info {
      flex: 1 1 300px;
    }
    #contacto img {
      width: 160px;
      height: 160px;
      object-fit: contain;
      border-radius: 10px;
    }
    form {
      flex: 1 1 300px;
      display: flex;
      flex-direction: column;
      gap: 0.8rem;
    }
    input, textarea {
      padding: 0.8rem;
      border: 1px solid #ccc;
      border-radius: 6px;
      font-size: 1rem;
    }
    input:focus, textarea:focus {
      outline: none;
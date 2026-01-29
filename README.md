## 📋 Описание проекта

Автоматизированные тесты для интернет-магазина **Lime Store** (https://limestore.com/ru_ru), демонстрирующие работу с различными типами локаторов и стратегиями ожиданий в Selenium.

## 🎯 Цели проекта

- Изучение и практика различных типов локаторов (ID, Name, Class, Tag, CSS Selector, XPath)
- Освоение стратегий ожиданий: Implicit, Explicit и Fluent Wait
- Проверка базовых функций веб-интерфейса магазина
- Развитие навыков автоматизации тестирования на Java

## 🛠️ Технологический стек

### Основные зависимости
- **Java 21** - язык программирования
- **Selenium WebDriver 4.40.0** - фреймворк для автоматизации браузера
- **JUnit 5.10.0** - фреймворк для тестирования
- **WebDriverManager 6.3.3** - автоматическое управление драйверами браузеров

## 🚀 Быстрый старт

### Требования
- Java 21 или выше
- Maven 3.6+
- Git

### Установка и запуск

1. **Клонирование репозитория**
   \`\`\`bash
   git clone https://github.com/Andrewww555/test-lime.git
   cd test-lime
   \`\`\`

2. **Установка зависимостей**
   \`\`\`bash
   mvn clean install
   \`\`\`

3. **Запуск всех тестов**
   \`\`\`bash
   mvn test
   \`\`\`

4. **Запуск конкретного теста**
   \`\`\`bash
   mvn test -Dtest=FirstTest#checkTitle
   \`\`\`

## 📊 Тестовые сценарии

### 1. Проверка заголовка страницы (\`checkTitle\`)
Проверяет корректность заголовка главной страницы магазина.

### 2. Работа с локаторами CSS (\`checkLocatorsCss\`)
Демонстрирует использование различных типов локаторов:
- \`By.id()\` - поиск по идентификатору
- \`By.name()\` - поиск по имени
- \`By.className()\` - поиск по классу
- \`By.tagName()\` - поиск по тегу
- \`By.cssSelector()\` - поиск по CSS селектору

### 3. Работа с XPath (\`checkXpath\`)
Примеры использования различных видов XPath:
- Абсолютный/относительный путь
- Поиск по атрибутам
- Использование функций \`normalize-space()\` и \`contains()\`
- Работа с позициями элементов (\`position()=last()\`)

### 4. Implicit Wait (\`checkImplicitWait\`)
Глобальное неявное ожидание для всех операций поиска элементов.

### 5. Explicit Wait (\`checkExplicitWait\`)
Явные ожидания с использованием \`WebDriverWait\`:
- Ожидание заголовка страницы
- Ожидание видимости элемента
- Ожидание кликабельности элемента
- Ожидание текста в элементе

### 6. Fluent Wait (\`checkFluentWait\`)
Гибкое ожидание с настраиваемыми параметрами:
- Таймаут 10 секунд
- Опрос каждые 200 мс
- Игнорирование \`NoSuchElementException\`

## 💡 Примеры кода

### Базовый класс для инициализации драйвера
\`\`\`java
import io.github.bonigarcia.wdm.WebDriverManager;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class BaseTest {
    protected WebDriver driver;

    @BeforeEach
    public void setUp() {
        WebDriverManager.chromedriver().setup();
        driver = new ChromeDriver();
    }

    @AfterEach
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
\`\`\`

### Пример теста с локаторами
\`\`\`java
@Test
public void checkLocatorsCss() throws InterruptedException {
    driver.get(\"https://limestore.com/ru_ru/\");
    
    WebElement logo = driver.findElement(By.id(\"logo\"));
    assertTrue(logo.isDisplayed());
    
    List<WebElement> iconButtons = driver.findElements(By.className(\"btn-control\"));
    assertEquals(4, iconButtons.size());
}
\`\`\`

### Пример с Explicit Wait
\`\`\`java
@Test
public void checkExplicitWait() {
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    driver.get(\"https://limestore.com/ru_ru/product/...\");
    
    wait.until(ExpectedConditions.visibilityOfElementLocated(
        By.xpath(\"//div[@class='ProductTitlePrice__title']/h1\")));
}
\`\`\`

## 📝 Best Practices

- **Page Object Pattern** - для масштабирования проекта рекомендуется вынести локаторы в отдельные классы
- **Явные ожидания** - предпочтительнее неявных для более точного контроля
- **Избегание \`Thread.sleep()\`** - использовать ожидания вместо статических задержек
- **Описательные названия тестов** - методы должны чётко описывать проверяемую функциональность

## 🔧 Конфигурация проекта

### pom.xml
Основные настройки проекта:
\`\`\`xml
<properties>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
\`\`\`

## 📈 Планы по развитию

Возможные улучшения проекта:
- [ ] Реализация паттерна Page Object
- [ ] Добавление параметризованных тестов
- [ ] Интеграция с отчётностью (Allure)
- [ ] Настройка CI/CD (GitHub Actions)
- [ ] Добавление тестовых данных из внешних источников
- [ ] Кросс-браузерное тестирование

## 📄 Лицензия

Этот проект распространяется под лицензией MIT.

## 🤝 Контакты

- **Автор**: Andrew
- **GitHub**: [@Andrewww555](https://github.com/Andrewww555)

# Анализ архитектуры и рекомендации по модификации

## 📊 Текущая архитектура

### Основные компоненты

1. **Parser** - Парсит HTML и извлекает данные
2. **Page** - Модель данных (владелец, заказчики, ресурсы, задачи, цели)
3. **PresentationCreater** - Генерирует PowerPoint презентацию
4. **Data** - Модель для задач и целей (статус, период, описание, номер, команда)

### Текущая структура слайдов

Код генерирует **один тип слайда** с фиксированной структурой:
- Название команды
- Владелец продукта (с фото)
- Заказчики
- Ресурсы
- 4 колонки задач по статусам (Завершено, В работе, Запланировано, Проблемы/Риски)
- Таблица целей
- Легенда
- Номер страницы

## 🎯 Ответ на ваш вопрос

> **Нужно ли расписывать логику для каждого из 30 слайдов отдельно или достаточно что-то поправить?**

### ❌ НЕ ДОСТАТОЧНО просто поправить

Текущая архитектура **жёстко привязана** к одному типу слайда. Для поддержки разных типов слайдов (графики, дашборды и т.д.) требуется **рефакторинг архитектуры**.

### ✅ Что требуется сделать

## 🏗️ Рекомендуемая архитектура (Паттерн Strategy/Factory)

### 1. Создать абстракцию для типов слайдов

```java
// Базовый интерфейс для всех типов слайдов
public interface SlideGenerator {
    XSLFSlide generateSlide(XMLSlideShow ppt, SlideData data);
    String getSlideType();
}

// Модель данных для слайда
public abstract class SlideData {
    private int pageNumber;
    // Общие поля для всех слайдов
}
```

### 2. Реализовать конкретные генераторы слайдов

```java
// Текущий тип слайда
public class TaskStatusSlideGenerator implements SlideGenerator {
    @Override
    public XSLFSlide generateSlide(XMLSlideShow ppt, SlideData data) {
        TaskStatusSlideData taskData = (TaskStatusSlideData) data;
        // Текущая логика из PresentationCreater
    }
}

// Новый тип: слайд с графиками
public class ChartSlideGenerator implements SlideGenerator {
    @Override
    public XSLFSlide generateSlide(XMLSlideShow ppt, SlideData data) {
        ChartSlideData chartData = (ChartSlideData) data;
        // Логика создания графиков (bar chart, line chart, pie chart)
    }
}

// Новый тип: дашборд слайд
public class DashboardSlideGenerator implements SlideGenerator {
    @Override
    public XSLFSlide generateSlide(XMLSlideShow ppt, SlideData data) {
        DashboardSlideData dashData = (DashboardSlideData) data;
        // Логика создания дашборда с KPI метриками
    }
}
```

### 3. Фабрика для создания генераторов

```java
public class SlideGeneratorFactory {
    private Map<String, SlideGenerator> generators = new HashMap<>();
    
    public SlideGeneratorFactory() {
        // Регистрация всех типов слайдов
        register(new TaskStatusSlideGenerator());
        register(new ChartSlideGenerator());
        register(new DashboardSlideGenerator());
    }
    
    public SlideGenerator getGenerator(String type) {
        return generators.get(type);
    }
}
```

### 4. Конфигурация презентации

```java
// Конфигурация структуры презентации
public class PresentationConfig {
    private List<SlideConfig> slides;
    
    public static class SlideConfig {
        private String type; // "task_status", "chart", "dashboard"
        private Map<String, Object> parameters;
    }
}
```

## 📝 Модели данных для разных типов слайдов

### Для графиков (ChartSlideData)

```java
public class ChartSlideData extends SlideData {
    private String chartType; // "bar", "line", "pie", "combined"
    private String title;
    private List<ChartSeries> series;
    private ChartAxis xAxis;
    private ChartAxis yAxis;
    
    public static class ChartSeries {
        private String name;
        private List<DataPoint> data;
        private Color color;
    }
}
```

### Для дашборда (DashboardSlideData)

```java
public class DashboardSlideData extends SlideData {
    private String title;
    private List<KpiMetric> metrics;
    private List<MiniChart> miniCharts;
    private List<StatusIndicator> indicators;
    
    public static class KpiMetric {
        private String name;
        private String value;
        private String trend; // "up", "down", "stable"
        private String comparison; // "+15% vs last month"
    }
}
```

## 🔧 План рефакторинга

### Этап 1: Рефакторинг существующего кода (2-3 дня)

1. ✅ Создать интерфейс `SlideGenerator`
2. ✅ Выделить текущую логику в `TaskStatusSlideGenerator`
3. ✅ Создать базовую модель `SlideData`
4. ✅ Обновить `PresentationCreater` для работы с фабрикой

### Этап 2: Добавление поддержки графиков (3-5 дней)

1. ✅ Создать `ChartSlideGenerator`
2. ✅ Реализовать типы графиков:
   - Bar Chart (столбчатая диаграмма)
   - Line Chart (линейный график)
   - Pie Chart (круговая диаграмма)
   - Combined Chart (комбинированный)
3. ✅ Интеграция с Apache POI для создания графиков

**Пример кода для графика:**
```java
public class ChartSlideGenerator implements SlideGenerator {
    @Override
    public XSLFSlide generateSlide(XMLSlideShow ppt, SlideData data) {
        ChartSlideData chartData = (ChartSlideData) data;
        XSLFSlide slide = ppt.createSlide();
        
        // Создание графика через Apache POI
        XSLFChart chart = slide.createChart();
        // Настройка данных и внешнего вида
        
        return slide;
    }
}
```

### Этап 3: Добавление дашбордов (3-4 дня)

1. ✅ Создать `DashboardSlideGenerator`
2. ✅ Реализовать UI компоненты дашборда:
   - KPI карточки
   - Мини-графики (sparklines)
   - Индикаторы статуса
   - Таблицы метрик

### Этап 4: Конфигурация и парсинг (2-3 дня)

1. ✅ Расширить `Parser` для извлечения данных графиков
2. ✅ Добавить поддержку JSON/XML конфигурации презентации
3. ✅ Реализовать маппинг HTML -> различные типы слайдов

## 📋 Пример конфигурации презентации

```json
{
  "slides": [
    {
      "type": "task_status",
      "title": "Статус задач команды Alpha",
      "data_source": "html_table_1"
    },
    {
      "type": "chart",
      "chart_type": "bar",
      "title": "Прогресс по месяцам",
      "data_source": "html_chart_data_1"
    },
    {
      "type": "dashboard",
      "title": "KPI Dashboard Q1 2026",
      "metrics": [...]
    }
  ]
}
```

## ⚠️ Важные моменты

### Apache POI для графиков

Apache POI поддерживает создание графиков через:
- `XSLFChart` - основной класс для графиков
- `XDDFChartData` - данные для графиков
- Типы: BAR, LINE, PIE, SCATTER, AREA и др.

### Ограничения текущего подхода

1. **Парсинг HTML** - текущий парсер извлекает только табличные данные. Для графиков нужно:
   - Парсить данные графиков из HTML
   - ИЛИ использовать отдельный источник данных (JSON, API)

2. **Шаблон презентации** - текущий `blankPresentation.pptx` используется как шаблон. Для разных типов слайдов может потребоваться:
   - Несколько шаблонов
   - ИЛИ программное создание всех элементов

## 🎨 Рекомендации по реализации графиков

### Использование готовых библиотек

```java
// Apache POI - создание графика
import org.apache.poi.xddf.usermodel.chart.*;
import org.apache.poi.xslf.usermodel.XSLFChart;

public void createBarChart(XSLFSlide slide, ChartSlideData data) {
    XSLFChart chart = slide.createChart();
    
    // Настройка типа графика
    XDDFCategoryAxis bottomAxis = chart.createCategoryAxis(AxisPosition.BOTTOM);
    XDDFValueAxis leftAxis = chart.createValueAxis(AxisPosition.LEFT);
    
    // Данные
    XDDFBarChartData barChart = (XDDFBarChartData) chart.createData(
        ChartTypes.BAR, bottomAxis, leftAxis
    );
    
    // Добавление серий данных
    for (ChartSeries series : data.getSeries()) {
        XDDFChartData.Series chartSeries = barChart.addSeries(
            createCategoryDataSource(series.getCategories()),
            createNumericDataSource(series.getValues())
        );
        chartSeries.setTitle(series.getName(), null);
    }
    
    chart.plot(barChart);
}
```

## 💡 Альтернативный подход (более простой)

Если вам нужен быстрый результат без глубокого рефакторинга:

### Вариант А: Метод для каждого типа слайда

```java
public class PresentationCreater {
    // Существующий метод
    private void createTaskStatusSlide(Page page, XSLFSlide slide, XMLSlideShow ppt) {
        // Текущая логика
    }
    
    // Новый метод для графиков
    private void createChartSlide(ChartData data, XSLFSlide slide, XMLSlideShow ppt) {
        // Логика создания графика
    }
    
    // Новый метод для дашборда
    private void createDashboardSlide(DashboardData data, XSLFSlide slide, XMLSlideShow ppt) {
        // Логика создания дашборда
    }
    
    // Основной метод выбирает нужный генератор
    public void createPresentation(List<SlideRequest> requests) {
        for (SlideRequest request : requests) {
            switch (request.getType()) {
                case "task_status": createTaskStatusSlide(...); break;
                case "chart": createChartSlide(...); break;
                case "dashboard": createDashboardSlide(...); break;
            }
        }
    }
}
```

**Плюсы:** Быстрая реализация  
**Минусы:** Растёт сложность при добавлении новых типов

## 📊 Итоговая рекомендация

### Для 30+ слайдов РЕКОМЕНДУЮ:

1. **Рефакторинг с паттерном Strategy/Factory** (Этапы 1-4)
   - Время: ~10-15 дней
   - Масштабируемость: ⭐⭐⭐⭐⭐
   - Поддерживаемость: ⭐⭐⭐⭐⭐

2. **Создать библиотеку переиспользуемых компонентов:**
   - Генераторы графиков (bar, line, pie)
   - Компоненты дашборда (KPI cards, status badges)
   - Утилиты для работы с цветами, шрифтами, позиционированием

3. **Конфигурация через JSON/YAML:**
   - Описать структуру всех 30 слайдов в конфиге
   - Генератор читает конфиг и создаёт презентацию

### Для быстрого прототипа:

Используйте **Вариант А** - добавьте методы для каждого типа слайда прямо в `PresentationCreater`. Это быстро, но не масштабируемо.

## 📚 Необходимые зависимости

```xml
<dependencies>
    <!-- Для работы с PowerPoint -->
    <dependency>
        <groupId>org.apache.poi</groupId>
        <artifactId>poi-ooxml</artifactId>
        <version>5.2.5</version>
    </dependency>
    
    <!-- Для графиков -->
    <dependency>
        <groupId>org.apache.poi</groupId>
        <artifactId>poi-ooxml-schemas</artifactId>
        <version>5.2.5</version>
    </dependency>
</dependencies>
```

## 🎯 Следующие шаги

1. Определите, какие типы слайдов вам нужны (список из 30)
2. Группируйте их по категориям (статус, графики, дашборды, текст, и т.д.)
3. Выберите подход: рефакторинг (долго, масштабируемо) vs быстрый прототип
4. Создайте примеры данных для каждого типа слайда
5. Начните с реализации одного нового типа слайда как proof of concept

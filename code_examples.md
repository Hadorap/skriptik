# Примеры кода реализации

## 1. Базовый интерфейс SlideGenerator

```java
package org.example.presentation.generators;

import org.apache.poi.xslf.usermodel.XMLSlideShow;
import org.apache.poi.xslf.usermodel.XSLFSlide;
import org.example.presentation.data.SlideData;

public interface SlideGenerator {
    /**
     * Генерирует слайд на основе переданных данных
     * @param ppt Презентация PowerPoint
     * @param data Данные для слайда
     * @return Созданный слайд
     */
    XSLFSlide generateSlide(XMLSlideShow ppt, SlideData data);
    
    /**
     * Возвращает тип слайда (уникальный идентификатор)
     */
    String getSlideType();
}
```

## 2. Абстрактная модель данных

```java
package org.example.presentation.data;

public abstract class SlideData {
    private int pageNumber;
    private String title;
    private boolean showPageNumber = true;
    private boolean showHeader = true;
    
    // Getters and setters
    public int getPageNumber() { return pageNumber; }
    public void setPageNumber(int pageNumber) { this.pageNumber = pageNumber; }
    
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    
    public boolean isShowPageNumber() { return showPageNumber; }
    public void setShowPageNumber(boolean showPageNumber) { 
        this.showPageNumber = showPageNumber; 
    }
    
    public boolean isShowHeader() { return showHeader; }
    public void setShowHeader(boolean showHeader) { 
        this.showHeader = showHeader; 
    }
}
```

## 3. Модель данных для графика

```java
package org.example.presentation.data;

import java.awt.Color;
import java.util.ArrayList;
import java.util.List;

public class ChartSlideData extends SlideData {
    private ChartType chartType;
    private List<ChartSeries> series = new ArrayList<>();
    private String xAxisLabel;
    private String yAxisLabel;
    private boolean showLegend = true;
    
    public enum ChartType {
        BAR, LINE, PIE, AREA, SCATTER, COMBINATION
    }
    
    public static class ChartSeries {
        private String name;
        private List<String> categories; // Для оси X
        private List<Double> values;     // Для оси Y
        private Color color;
        
        public ChartSeries(String name) {
            this.name = name;
            this.categories = new ArrayList<>();
            this.values = new ArrayList<>();
        }
        
        public void addDataPoint(String category, Double value) {
            categories.add(category);
            values.add(value);
        }
        
        // Getters and setters
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
        
        public List<String> getCategories() { return categories; }
        public void setCategories(List<String> categories) { 
            this.categories = categories; 
        }
        
        public List<Double> getValues() { return values; }
        public void setValues(List<Double> values) { this.values = values; }
        
        public Color getColor() { return color; }
        public void setColor(Color color) { this.color = color; }
    }
    
    // Getters and setters
    public ChartType getChartType() { return chartType; }
    public void setChartType(ChartType chartType) { this.chartType = chartType; }
    
    public List<ChartSeries> getSeries() { return series; }
    public void addSeries(ChartSeries series) { this.series.add(series); }
    
    public String getXAxisLabel() { return xAxisLabel; }
    public void setXAxisLabel(String xAxisLabel) { this.xAxisLabel = xAxisLabel; }
    
    public String getYAxisLabel() { return yAxisLabel; }
    public void setYAxisLabel(String yAxisLabel) { this.yAxisLabel = yAxisLabel; }
    
    public boolean isShowLegend() { return showLegend; }
    public void setShowLegend(boolean showLegend) { 
        this.showLegend = showLegend; 
    }
}
```

## 4. Генератор графиков

```java
package org.example.presentation.generators;

import org.apache.poi.ss.util.CellRangeAddress;
import org.apache.poi.xddf.usermodel.chart.*;
import org.apache.poi.xslf.usermodel.*;
import org.example.presentation.data.ChartSlideData;
import org.example.presentation.data.SlideData;

import java.awt.*;
import java.awt.geom.Rectangle2D;

public class ChartSlideGenerator implements SlideGenerator {
    
    private static final double CHART_X = 50;
    private static final double CHART_Y = 100;
    private static final double CHART_WIDTH = 600;
    private static final double CHART_HEIGHT = 400;
    
    @Override
    public XSLFSlide generateSlide(XMLSlideShow ppt, SlideData data) {
        ChartSlideData chartData = (ChartSlideData) data;
        XSLFSlide slide = ppt.createSlide();
        
        // Добавляем заголовок
        if (chartData.isShowHeader()) {
            addTitle(slide, chartData.getTitle());
        }
        
        // Создаём график
        switch (chartData.getChartType()) {
            case BAR:
                createBarChart(slide, chartData);
                break;
            case LINE:
                createLineChart(slide, chartData);
                break;
            case PIE:
                createPieChart(slide, chartData);
                break;
            default:
                throw new IllegalArgumentException(
                    "Unsupported chart type: " + chartData.getChartType()
                );
        }
        
        // Добавляем номер страницы
        if (chartData.isShowPageNumber()) {
            addPageNumber(slide, chartData.getPageNumber());
        }
        
        return slide;
    }
    
    @Override
    public String getSlideType() {
        return "chart";
    }
    
    private void createBarChart(XSLFSlide slide, ChartSlideData data) {
        // Создание столбчатой диаграммы
        XSLFChart chart = slide.createChart(
            new Rectangle2D.Double(CHART_X, CHART_Y, CHART_WIDTH, CHART_HEIGHT)
        );
        
        // Оси
        XDDFCategoryAxis bottomAxis = chart.createCategoryAxis(AxisPosition.BOTTOM);
        bottomAxis.setTitle(data.getXAxisLabel());
        
        XDDFValueAxis leftAxis = chart.createValueAxis(AxisPosition.LEFT);
        leftAxis.setTitle(data.getYAxisLabel());
        leftAxis.setCrosses(AxisCrosses.AUTO_ZERO);
        
        // Данные
        XDDFBarChartData barChart = (XDDFBarChartData) chart.createData(
            ChartTypes.BAR, 
            bottomAxis, 
            leftAxis
        );
        barChart.setBarDirection(BarDirection.COL); // Вертикальные столбцы
        
        // Добавление серий
        for (ChartSlideData.ChartSeries series : data.getSeries()) {
            XDDFCategoryDataSource categories = XDDFDataSourcesFactory.fromArray(
                series.getCategories().toArray(new String[0])
            );
            XDDFNumericalDataSource<Double> values = XDDFDataSourcesFactory.fromArray(
                series.getValues().toArray(new Double[0])
            );
            
            XDDFBarChartData.Series chartSeries = (XDDFBarChartData.Series) 
                barChart.addSeries(categories, values);
            chartSeries.setTitle(series.getName(), null);
            
            // Установка цвета (если указан)
            if (series.getColor() != null) {
                // Код для установки цвета серии
                // В Apache POI это делается через XDDFSolidFillProperties
            }
        }
        
        chart.plot(barChart);
    }
    
    private void createLineChart(XSLFSlide slide, ChartSlideData data) {
        XSLFChart chart = slide.createChart(
            new Rectangle2D.Double(CHART_X, CHART_Y, CHART_WIDTH, CHART_HEIGHT)
        );
        
        XDDFCategoryAxis bottomAxis = chart.createCategoryAxis(AxisPosition.BOTTOM);
        bottomAxis.setTitle(data.getXAxisLabel());
        
        XDDFValueAxis leftAxis = chart.createValueAxis(AxisPosition.LEFT);
        leftAxis.setTitle(data.getYAxisLabel());
        
        XDDFLineChartData lineChart = (XDDFLineChartData) chart.createData(
            ChartTypes.LINE, 
            bottomAxis, 
            leftAxis
        );
        
        for (ChartSlideData.ChartSeries series : data.getSeries()) {
            XDDFCategoryDataSource categories = XDDFDataSourcesFactory.fromArray(
                series.getCategories().toArray(new String[0])
            );
            XDDFNumericalDataSource<Double> values = XDDFDataSourcesFactory.fromArray(
                series.getValues().toArray(new Double[0])
            );
            
            XDDFLineChartData.Series chartSeries = (XDDFLineChartData.Series) 
                lineChart.addSeries(categories, values);
            chartSeries.setTitle(series.getName(), null);
            chartSeries.setSmooth(true); // Сглаживание линии
        }
        
        chart.plot(lineChart);
    }
    
    private void createPieChart(XSLFSlide slide, ChartSlideData data) {
        // Круговая диаграмма поддерживает только одну серию
        if (data.getSeries().isEmpty()) {
            throw new IllegalArgumentException("Pie chart requires at least one series");
        }
        
        XSLFChart chart = slide.createChart(
            new Rectangle2D.Double(CHART_X, CHART_Y, CHART_WIDTH, CHART_HEIGHT)
        );
        
        XDDFPieChartData pieChart = (XDDFPieChartData) chart.createData(
            ChartTypes.PIE, 
            null, 
            null
        );
        
        ChartSlideData.ChartSeries series = data.getSeries().get(0);
        XDDFCategoryDataSource categories = XDDFDataSourcesFactory.fromArray(
            series.getCategories().toArray(new String[0])
        );
        XDDFNumericalDataSource<Double> values = XDDFDataSourcesFactory.fromArray(
            series.getValues().toArray(new Double[0])
        );
        
        pieChart.addSeries(categories, values);
        chart.plot(pieChart);
    }
    
    private void addTitle(XSLFSlide slide, String title) {
        XSLFTextBox titleBox = slide.createTextBox();
        titleBox.setAnchor(new Rectangle2D.Double(50, 20, 620, 60));
        
        XSLFTextRun text = titleBox.setText(title);
        text.setFontSize(28.0);
        text.setFontColor(Color.BLACK);
        text.setFontFamily("SB Sans Display Semibold");
    }
    
    private void addPageNumber(XSLFSlide slide, int pageNumber) {
        // Аналогично существующей реализации
    }
}
```

## 5. Модель данных для дашборда

```java
package org.example.presentation.data;

import java.awt.Color;
import java.util.ArrayList;
import java.util.List;

public class DashboardSlideData extends SlideData {
    private List<KpiMetric> metrics = new ArrayList<>();
    private List<MiniChart> miniCharts = new ArrayList<>();
    
    public static class KpiMetric {
        private String name;
        private String value;
        private String unit;
        private Trend trend;
        private String comparison; // например, "+15% vs прошлый месяц"
        private Color backgroundColor;
        
        public enum Trend {
            UP, DOWN, STABLE
        }
        
        // Getters and setters
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
        
        public String getValue() { return value; }
        public void setValue(String value) { this.value = value; }
        
        public String getUnit() { return unit; }
        public void setUnit(String unit) { this.unit = unit; }
        
        public Trend getTrend() { return trend; }
        public void setTrend(Trend trend) { this.trend = trend; }
        
        public String getComparison() { return comparison; }
        public void setComparison(String comparison) { 
            this.comparison = comparison; 
        }
        
        public Color getBackgroundColor() { return backgroundColor; }
        public void setBackgroundColor(Color backgroundColor) { 
            this.backgroundColor = backgroundColor; 
        }
    }
    
    public static class MiniChart {
        private String title;
        private List<Double> values;
        private ChartType chartType;
        
        public enum ChartType {
            SPARKLINE, BAR_MINI, PIE_MINI
        }
        
        // Getters and setters
        public String getTitle() { return title; }
        public void setTitle(String title) { this.title = title; }
        
        public List<Double> getValues() { return values; }
        public void setValues(List<Double> values) { this.values = values; }
        
        public ChartType getChartType() { return chartType; }
        public void setChartType(ChartType chartType) { 
            this.chartType = chartType; 
        }
    }
    
    // Getters and setters
    public List<KpiMetric> getMetrics() { return metrics; }
    public void addMetric(KpiMetric metric) { this.metrics.add(metric); }
    
    public List<MiniChart> getMiniCharts() { return miniCharts; }
    public void addMiniChart(MiniChart chart) { this.miniCharts.add(chart); }
}
```

## 6. Фабрика генераторов

```java
package org.example.presentation.generators;

import java.util.HashMap;
import java.util.Map;

public class SlideGeneratorFactory {
    private final Map<String, SlideGenerator> generators = new HashMap<>();
    
    public SlideGeneratorFactory() {
        // Регистрация всех доступных генераторов
        register(new TaskStatusSlideGenerator());
        register(new ChartSlideGenerator());
        register(new DashboardSlideGenerator());
        // Добавьте другие генераторы по необходимости
    }
    
    /**
     * Регистрирует новый генератор слайдов
     */
    public void register(SlideGenerator generator) {
        generators.put(generator.getSlideType(), generator);
    }
    
    /**
     * Получает генератор по типу слайда
     * @param slideType Тип слайда (например, "chart", "dashboard")
     * @return Генератор или null, если не найден
     */
    public SlideGenerator getGenerator(String slideType) {
        SlideGenerator generator = generators.get(slideType);
        if (generator == null) {
            throw new IllegalArgumentException(
                "No generator found for slide type: " + slideType
            );
        }
        return generator;
    }
    
    /**
     * Проверяет, зарегистрирован ли генератор для заданного типа
     */
    public boolean hasGenerator(String slideType) {
        return generators.containsKey(slideType);
    }
}
```

## 7. Обновлённый PresentationCreater

```java
package org.example.presentation;

import org.apache.poi.xslf.usermodel.XMLSlideShow;
import org.apache.poi.xslf.usermodel.XSLFSlide;
import org.example.parser.Page;
import org.example.presentation.data.*;
import org.example.presentation.generators.*;

import java.io.FileOutputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class PresentationCreater {
    
    private final SlideGeneratorFactory factory;
    
    public PresentationCreater() {
        this.factory = new SlideGeneratorFactory();
    }
    
    /**
     * Создаёт презентацию на основе конфигурации слайдов
     */
    public void createPresentation(List<SlideRequest> slideRequests, String outputPath) 
            throws IOException {
        XMLSlideShow ppt = new XMLSlideShow();
        
        int pageNumber = 1;
        for (SlideRequest request : slideRequests) {
            // Устанавливаем номер страницы
            request.getData().setPageNumber(pageNumber++);
            
            // Получаем нужный генератор
            SlideGenerator generator = factory.getGenerator(request.getSlideType());
            
            // Генерируем слайд
            generator.generateSlide(ppt, request.getData());
        }
        
        // Сохраняем презентацию
        try (FileOutputStream out = new FileOutputStream(outputPath)) {
            ppt.write(out);
        }
        
        System.out.println("Презентация сохранена: " + outputPath);
    }
    
    /**
     * Старый метод для обратной совместимости
     */
    public void createPresentation(Page page) throws IOException {
        // Конвертируем Page в список SlideRequest
        List<SlideRequest> requests = convertPageToSlideRequests(page);
        createPresentation(requests, "powerpoint.pptx");
    }
    
    private List<SlideRequest> convertPageToSlideRequests(Page page) {
        List<SlideRequest> requests = new ArrayList<>();
        
        // Создаём TaskStatusSlideData из данных Page
        TaskStatusSlideData taskData = new TaskStatusSlideData();
        taskData.setTitle(page.getTeam());
        taskData.setOwnerName(page.getOwnerName());
        taskData.setCustomers(page.getCustomers());
        taskData.setResources(page.getResources());
        taskData.setTasks(page.getTasks());
        taskData.setPurposes(page.getPurposes());
        
        requests.add(new SlideRequest("task_status", taskData));
        
        return requests;
    }
    
    /**
     * Класс-запрос на создание слайда
     */
    public static class SlideRequest {
        private final String slideType;
        private final SlideData data;
        
        public SlideRequest(String slideType, SlideData data) {
            this.slideType = slideType;
            this.data = data;
        }
        
        public String getSlideType() { return slideType; }
        public SlideData getData() { return data; }
    }
}
```

## 8. Пример использования

```java
package org.example;

import org.example.presentation.PresentationCreater;
import org.example.presentation.data.ChartSlideData;
import org.example.presentation.data.DashboardSlideData;

import java.awt.Color;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class ExampleUsage {
    
    public static void main(String[] args) throws IOException {
        PresentationCreater creator = new PresentationCreater();
        List<PresentationCreater.SlideRequest> requests = new ArrayList<>();
        
        // Слайд 1: График продаж
        ChartSlideData salesChart = createSalesChart();
        requests.add(new PresentationCreater.SlideRequest("chart", salesChart));
        
        // Слайд 2: Dashboard с KPI
        DashboardSlideData dashboard = createDashboard();
        requests.add(new PresentationCreater.SlideRequest("dashboard", dashboard));
        
        // Слайды 3-30: Другие типы слайдов...
        
        // Генерируем презентацию
        creator.createPresentation(requests, "output/presentation.pptx");
    }
    
    private static ChartSlideData createSalesChart() {
        ChartSlideData chartData = new ChartSlideData();
        chartData.setTitle("Продажи по месяцам 2026");
        chartData.setChartType(ChartSlideData.ChartType.BAR);
        chartData.setXAxisLabel("Месяц");
        chartData.setYAxisLabel("Продажи (млн руб.)");
        
        // Серия 1: План
        ChartSlideData.ChartSeries planSeries = new ChartSlideData.ChartSeries("План");
        planSeries.addDataPoint("Янв", 100.0);
        planSeries.addDataPoint("Фев", 120.0);
        planSeries.addDataPoint("Мар", 115.0);
        planSeries.setColor(Color.decode("#418FF2"));
        chartData.addSeries(planSeries);
        
        // Серия 2: Факт
        ChartSlideData.ChartSeries factSeries = new ChartSlideData.ChartSeries("Факт");
        factSeries.addDataPoint("Янв", 105.0);
        factSeries.addDataPoint("Фев", 125.0);
        factSeries.addDataPoint("Мар", 130.0);
        factSeries.setColor(Color.decode("#00B050"));
        chartData.addSeries(factSeries);
        
        return chartData;
    }
    
    private static DashboardSlideData createDashboard() {
        DashboardSlideData dashboard = new DashboardSlideData();
        dashboard.setTitle("KPI Dashboard Q1 2026");
        
        // Метрика 1: Выручка
        DashboardSlideData.KpiMetric revenue = new DashboardSlideData.KpiMetric();
        revenue.setName("Выручка");
        revenue.setValue("345");
        revenue.setUnit("млн ₽");
        revenue.setTrend(DashboardSlideData.KpiMetric.Trend.UP);
        revenue.setComparison("+15% vs Q4 2025");
        revenue.setBackgroundColor(Color.decode("#00B050"));
        dashboard.addMetric(revenue);
        
        // Метрика 2: Клиенты
        DashboardSlideData.KpiMetric customers = new DashboardSlideData.KpiMetric();
        customers.setName("Новые клиенты");
        customers.setValue("1,234");
        customers.setUnit("шт");
        customers.setTrend(DashboardSlideData.KpiMetric.Trend.UP);
        customers.setComparison("+8% vs Q4 2025");
        customers.setBackgroundColor(Color.decode("#418FF2"));
        dashboard.addMetric(customers);
        
        return dashboard;
    }
}
```

## 9. Конфигурация через JSON (опционально)

```json
{
  "presentation": {
    "title": "Квартальный отчёт Q1 2026",
    "author": "Иван Иванов",
    "slides": [
      {
        "type": "task_status",
        "title": "Статус задач команды Alpha",
        "data": {
          "team": "Digital Transformation",
          "owner": "Иван Петров",
          "tasks": [...]
        }
      },
      {
        "type": "chart",
        "title": "Динамика продаж",
        "data": {
          "chartType": "LINE",
          "xAxisLabel": "Месяц",
          "yAxisLabel": "Продажи (млн)",
          "series": [
            {
              "name": "2026",
              "categories": ["Янв", "Фев", "Мар"],
              "values": [100, 120, 135]
            }
          ]
        }
      }
    ]
  }
}
```

## 10. Загрузка конфигурации из JSON

```java
package org.example.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.example.presentation.PresentationCreater;
import org.example.presentation.data.*;

import java.io.File;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public class PresentationConfigLoader {
    
    private final ObjectMapper objectMapper = new ObjectMapper();
    
    public List<PresentationCreater.SlideRequest> loadFromJson(String configPath) 
            throws IOException {
        
        // Загружаем JSON
        Map<String, Object> config = objectMapper.readValue(
            new File(configPath), 
            Map.class
        );
        
        List<PresentationCreater.SlideRequest> requests = new ArrayList<>();
        
        // Парсим секцию "slides"
        List<Map<String, Object>> slides = 
            (List<Map<String, Object>>) 
            ((Map<String, Object>) config.get("presentation")).get("slides");
        
        for (Map<String, Object> slideConfig : slides) {
            String type = (String) slideConfig.get("type");
            SlideData data = createSlideData(type, slideConfig);
            requests.add(new PresentationCreater.SlideRequest(type, data));
        }
        
        return requests;
    }
    
    private SlideData createSlideData(String type, Map<String, Object> config) {
        switch (type) {
            case "chart":
                return parseChartData(config);
            case "dashboard":
                return parseDashboardData(config);
            case "task_status":
                return parseTaskStatusData(config);
            default:
                throw new IllegalArgumentException("Unknown slide type: " + type);
        }
    }
    
    private ChartSlideData parseChartData(Map<String, Object> config) {
        // Парсинг данных графика из JSON
        ChartSlideData chartData = new ChartSlideData();
        chartData.setTitle((String) config.get("title"));
        // ... остальная логика парсинга
        return chartData;
    }
    
    // Другие методы парсинга...
    
    private DashboardSlideData parseDashboardData(Map<String, Object> config) {
        // TODO: implement
        return new DashboardSlideData();
    }
    
    private TaskStatusSlideData parseTaskStatusData(Map<String, Object> config) {
        // TODO: implement
        return new TaskStatusSlideData();
    }
}
```

# Диаграммы архитектуры генератора презентаций

## Текущая архитектура

```mermaid
graph TB
    Main[Main] --> Parser[Parser]
    Main --> Connection[Connection]
    Parser --> Page[Page Model]
    Page --> PresentationCreater[PresentationCreater]
    PresentationCreater --> PPT[PowerPoint File]
    
    style PresentationCreater fill:#ff6b6b
    style PPT fill:#4ecdc4
```

**Проблема:** PresentationCreater жёстко привязан к одному типу слайда

## Рекомендуемая архитектура (Strategy Pattern)

```mermaid
graph TB
    Main[Main] --> Parser[Parser]
    Parser --> Page[Page Model]
    Page --> PresentationCreater[PresentationCreater]
    
    PresentationCreater --> Factory[SlideGeneratorFactory]
    
    Factory --> Gen1[TaskStatusSlideGenerator]
    Factory --> Gen2[ChartSlideGenerator]
    Factory --> Gen3[DashboardSlideGenerator]
    Factory --> Gen4[TextSlideGenerator]
    Factory --> Gen5[ImageSlideGenerator]
    
    Gen1 --> PPT[PowerPoint File]
    Gen2 --> PPT
    Gen3 --> PPT
    Gen4 --> PPT
    Gen5 --> PPT
    
    style Factory fill:#ffd93d
    style Gen1 fill:#6bcf7f
    style Gen2 fill:#6bcf7f
    style Gen3 fill:#6bcf7f
    style Gen4 fill:#6bcf7f
    style Gen5 fill:#6bcf7f
    style PPT fill:#4ecdc4
```

## Поток данных для разных типов слайдов

```mermaid
graph LR
    HTML[HTML Data] --> Parser[Parser]
    
    Parser --> TaskData[TaskStatusSlideData]
    Parser --> ChartData[ChartSlideData]
    Parser --> DashData[DashboardSlideData]
    
    TaskData --> TaskGen[TaskStatusGenerator]
    ChartData --> ChartGen[ChartGenerator]
    DashData --> DashGen[DashboardGenerator]
    
    TaskGen --> Slide1[Slide 1-10]
    ChartGen --> Slide2[Slide 11-20]
    DashGen --> Slide3[Slide 21-30]
    
    style Parser fill:#ffd93d
    style TaskData fill:#a8dadc
    style ChartData fill:#a8dadc
    style DashData fill:#a8dadc
```

## Иерархия классов

```mermaid
classDiagram
    class SlideGenerator {
        <<interface>>
        +generateSlide(ppt, data) XSLFSlide
        +getSlideType() String
    }
    
    class SlideData {
        <<abstract>>
        -pageNumber int
        -title String
    }
    
    class TaskStatusSlideGenerator {
        +generateSlide(ppt, data) XSLFSlide
        -addTaskColumns()
        -addLegend()
    }
    
    class ChartSlideGenerator {
        +generateSlide(ppt, data) XSLFSlide
        -createBarChart()
        -createLineChart()
        -createPieChart()
    }
    
    class DashboardSlideGenerator {
        +generateSlide(ppt, data) XSLFSlide
        -addKpiCards()
        -addMiniCharts()
        -addStatusIndicators()
    }
    
    class TaskStatusSlideData {
        -tasks List~Data~
        -purposes List~Data~
        -owner String
    }
    
    class ChartSlideData {
        -chartType String
        -series List~ChartSeries~
        -xAxis ChartAxis
        -yAxis ChartAxis
    }
    
    class DashboardSlideData {
        -metrics List~KpiMetric~
        -miniCharts List~MiniChart~
        -indicators List~StatusIndicator~
    }
    
    SlideGenerator <|.. TaskStatusSlideGenerator
    SlideGenerator <|.. ChartSlideGenerator
    SlideGenerator <|.. DashboardSlideGenerator
    
    SlideData <|-- TaskStatusSlideData
    SlideData <|-- ChartSlideData
    SlideData <|-- DashboardSlideData
```

## Пример: Генерация 30-слайдовой презентации

```mermaid
sequenceDiagram
    participant Main
    participant Parser
    participant Config
    participant Factory
    participant Generators
    participant PPT
    
    Main->>Parser: parse(html)
    Parser->>Config: load slide config
    Config-->>Main: List<SlideConfig>
    
    loop For each SlideConfig (30 slides)
        Main->>Factory: getGenerator(type)
        Factory-->>Main: SlideGenerator
        Main->>Generators: generateSlide(ppt, data)
        Generators->>PPT: create slide elements
        PPT-->>Generators: XSLFSlide
        Generators-->>Main: completed slide
    end
    
    Main->>PPT: save("presentation.pptx")
```

## Типы слайдов для 30-слайдовой презентации

```mermaid
pie title "Распределение типов слайдов (пример)"
    "Task Status" : 10
    "Charts (Bar/Line/Pie)" : 8
    "Dashboard/KPI" : 5
    "Text/Content" : 4
    "Image/Media" : 3
```

## Компоненты для графиков (Apache POI)

```mermaid
graph TB
    ChartGen[ChartSlideGenerator] --> BarChart[Bar Chart]
    ChartGen --> LineChart[Line Chart]
    ChartGen --> PieChart[Pie Chart]
    ChartGen --> AreaChart[Area Chart]
    ChartGen --> ScatterChart[Scatter Chart]
    ChartGen --> ComboChart[Combination Chart]
    
    BarChart --> XDDFChart[XDDFChartData]
    LineChart --> XDDFChart
    PieChart --> XDDFChart
    AreaChart --> XDDFChart
    ScatterChart --> XDDFChart
    ComboChart --> XDDFChart
    
    XDDFChart --> Slide[XSLFSlide]
    
    style ChartGen fill:#ffd93d
    style XDDFChart fill:#4ecdc4
```

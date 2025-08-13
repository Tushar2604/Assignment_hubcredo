<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lead Qualification Workflow Diagram</title>
    <script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f5f5f5;
        }
        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        h1 {
            color: #333;
            text-align: center;
            margin-bottom: 30px;
        }
        .mermaid {
            text-align: center;
            margin: 20px 0;
        }
        .legend {
            margin-top: 30px;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 5px;
        }
        .legend h3 {
            margin-top: 0;
            color: #495057;
        }
        .legend-item {
            display: flex;
            align-items: center;
            margin: 10px 0;
        }
        .color-box {
            width: 20px;
            height: 20px;
            margin-right: 10px;
            border-radius: 3px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Lead Qualification and Automation Workflow</h1>
        
        <div class="mermaid">
            <!-- Your existing Mermaid code left unchanged -->
            graph TD
                A[Google Sheets - New Lead Added] --> B[n8n Automation Trigger]
                B --> C{Data Complete?}
                C -->|No| D[Data Enrichment Stage]
                C -->|Yes| E[Lead Qualification Stage]
                
                D --> D1[Apollo.io - Primary Enrichment]
                D --> D2[Hunter.io - Email Verification]
                D --> D3[LinkedIn Sales Navigator - Company & Title Check]
                D --> D4[ZoomInfo - Enterprise Enrichment]
                D1 --> E
                D2 --> E
                D3 --> E
                D4 --> E

                E --> E1{Job Title Matches<br/>Founder / CEO / Head of Sales?}
                E1 -->|No| F[Mark as Not Qualified]
                E1 -->|Yes| E2{Country is USA / UK / Canada?}
                E2 -->|No| F
                E2 -->|Yes| G[Mark as Qualified]

                G --> H[Instantly API Integration via n8n]
                H --> I[Add to Specific Email Campaign]
                I --> J[Update Google Sheets: Email Status = 'Queued']
                J --> K[Process Complete]

                style G fill:#90EE90
                style F fill:#FFB6C1
                style K fill:#87CEEB
                style D fill:#FFFACD
                style H fill:#DDA0DD
        </div>

        <div class="legend">
            <h3>Workflow Legend</h3>
            <div class="legend-item">
                <div class="color-box" style="background-color: #90EE90;"></div>
                <span><strong>Qualified Lead:</strong> Meets all criteria (Job Title + Country)</span>
            </div>
            <div class="legend-item">
                <div class="color-box" style="background-color: #FFB6C1;"></div>
                <span><strong>Not Qualified:</strong> Doesn't meet criteria</span>
            </div>
            <div class="legend-item">
                <div class="color-box" style="background-color: #87CEEB;"></div>
                <span><strong>Complete:</strong> Added to campaign and status updated</span>
            </div>
            <div class="legend-item">
                <div class="color-box" style="background-color: #FFFACD;"></div>
                <span><strong>Data Enrichment:</strong> Filling missing information</span>
            </div>
            <div class="legend-item">
                <div class="color-box" style="background-color: #DDA0DD;"></div>
                <span><strong>API Integration:</strong> Pushing leads to Instantly</span>
            </div>
        </div>

        <div class="legend">
            <h3>Key Tools Used</h3>
            <ul>
                <li><strong>Google Sheets API:</strong> Central lead database</li>
                <li><strong>n8n:</strong> Main automation engine</li>
                <li><strong>Apollo.io:</strong> Primary data enrichment</li>
                <li><strong>Hunter.io:</strong> Email verification</li>
                <li><strong>LinkedIn Sales Navigator:</strong> Company & job title verification</li>
                <li><strong>ZoomInfo:</strong> Enterprise-level enrichment</li>
                <li><strong>Instantly API:</strong> Email campaign integration</li>
            </ul>
        </div>
    </div>

    <script>
        mermaid.initialize({
            startOnLoad: true,
            theme: 'default',
            flowchart: {
                useMaxWidth: true,
                htmlLabels: true,
                curve: 'basis'
            }
        });
    </script>
</body>
</html>

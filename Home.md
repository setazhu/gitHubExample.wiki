
这是接口相关信息：


月报接口 API

http://serverip:port/cust/websniffer/statistic?op=monthlyReport&month=201806


响应：

响应中dataOfCurrentMonth 是当月的个KPI指标，也就是我们的报表页面的第一部分
dataOFMonthOnMonth 是用来出月度环比的也就是我们的报表页面的第二部分
dataOFBUMonthOnMonth 是用来出BU 月度环比的，也就是我们的报表页面的第三部分



{
  "datas": {
    "dataOfCurrentMonth" :
        [
                   {
            "name": "performance.ttfb",
            "value": 133
          },
                   {
            "name": "performance.fmp",
            "value": 3327
          },
  {
            "name": "performance.loaded",
            "value": 4430
          },
                  {
            "name": "performance.domReady",
            "value": 3299
          },
         {
           "name": "performance.tti",
            "value": 3329
          },
          {
            "name": "quality.requests.total",
            "value": 32
          },
         
          {
            "name": "quality.transfers.total",
            "value": 223251
          },
         {
            "name": "quality.pageSize",
            "value": 2088
          },
         {
            "name": "quality.errors",
            "value": 0
          },
          {
            "name": "quality.inaccessibles",
            "value": 0
          },
   
        
          {
            "name": "quality.doms",
            "value": 146
          },
         
          {
            "name": "performance.inputLatency",
            "value": 16
          },
         
          
          {
            "name": "quality.cookies",
            "value": 418
          },
          
          {
            "name": "quality.domains",
            "value": 4
          },
          
          {
            "name": "performance.fps",
            "value": 54
          },
          {
            "name": "performance.psi",
            "value": 3624
          }
        ],
"dataOFMonthOnMonth" : [
{"month":"201806","data":
[
                   {
            "name": "performance.ttfb",
            "value": 133
          },
                   {
            "name": "performance.fmp",
            "value": 3327
          },
  {
            "name": "performance.loaded",
            "value": 4430
          },
                  {
            "name": "performance.domReady",
            "value": 3299
          },
         {
            "name": "performance.tti",
            "value": 3329
          },
          {
            "name": "quality.requests.total",
            "value": 32
          },
         
          {
            "name": "quality.transfers.total",
            "value": 223251
          },
         {
            "name": "quality.pageSize",
            "value": 2088
          },
         {
            "name": "quality.errors",
            "value": 0
          },
          {
            "name": "quality.inaccessibles",
            "value": 0
          },
        
          {
            "name": "quality.doms",
            "value": 146
          },
         
          {
            "name": "performance.inputLatency",
            "value": 16
          },
         
          
          {
            "name": "quality.cookies",
            "value": 418
          },
          
          {
            "name": "quality.domains",
            "value": 4
          },
          
          {
            "name": "performance.fps",
            "value": 54
          },
          {
            "name": "performance.psi",
            "value": 3624
          }
        ]},
{"month":"201805","data":
[
                   {
            "name": "performance.ttfb",
            "value": 133
          },
                   {
            "name": "performance.fmp",
            "value": 3327
          },
  {
            "name": "performance.loaded",
            "value": 4430
          },
                  {
            "name": "performance.domReady",
            "value": 3299
          },
         {
            "name": "performance.tti",
            "value": 3329
          },
          {
            "name": "quality.requests.total",
            "value": 32
          },
         
          {
            "name": "quality.transfers.total",
            "value": 223251
          },
         {
            "name": "quality.pageSize",
            "value": 2088
          },
         {
            "name": "quality.errors",
            "value": 0
          },
          {
            "name": "quality.inaccessibles",
            "value": 0
          },
        
          {
            "name": "quality.doms",
            "value": 146
          },
         
          {
            "name": "performance.inputLatency",
            "value": 16
          },
         
          
          {
            "name": "quality.cookies",
            "value": 418
          },
          
          {
            "name": "quality.domains",
            "value": 4
          },
          
          {
            "name": "performance.fps",
            "value": 54
          },
          {
            "name": "performance.psi",
            "value": 3624
          }
        ]}
],
"dataOFBUMonthOnMonth" : [
{"month":"201805","data": [{"BU" : "creditcard", "data" :[
                   {
            "name": "performance.ttfb",
            "value": 133
          },
                   {
            "name": "performance.fmp",
            "value": 3327
          },
  {
            "name": "performance.loaded",
            "value": 4430
          },
                  {
            "name": "performance.domReady",
            "value": 3299
          },
         {
            "name": "performance.tti",
            "value": 3329
          },
          {
            "name": "quality.requests.total",
            "value": 32
          },
         
          {
            "name": "quality.transfers.total",
            "value": 223251
          },
         {
            "name": "quality.pageSize",
            "value": 2088
          },
         {
            "name": "quality.errors",
            "value": 0
          },
          {
            "name": "quality.inaccessibles",
            "value": 0
          },
        
          {
            "name": "quality.doms",
            "value": 146
          },
         
          {
            "name": "performance.inputLatency",
            "value": 16
          },
         
          
          {
            "name": "quality.cookies",
            "value": 418
          },
          
          {
            "name": "quality.domains",
            "value": 4
          },
          
          {
            "name": "performance.fps",
            "value": 54
          },
          {
            "name": "performance.psi",
            "value": 3624
          }
        ]},
{"BU" : "AUM", "data" :[
                   {
            "name": "performance.ttfb",
            "value": 133
          },
                   {
            "name": "performance.fmp",
            "value": 3327
          },
  {
            "name": "performance.loaded",
            "value": 4430
          },
                  {
            "name": "performance.domReady",
            "value": 3299
          },
         {
            "name": "performance.tti",
            "value": 3329
          },
          {
            "name": "quality.requests.total",
            "value": 32
          },
         
          {
            "name": "quality.transfers.total",
            "value": 223251
          },
         {
            "name": "quality.pageSize",
            "value": 2088
          },
         {
            "name": "quality.errors",
            "value": 0
          },
          {
            "name": "quality.inaccessibles",
            "value": 0
          },
        
          {
            "name": "quality.doms",
            "value": 146
          },
         
          {
            "name": "performance.inputLatency",
            "value": 16
          },
         
          
          {
            "name": "quality.cookies",
            "value": 418
          },
         
          {
            "name": "quality.domains",
            "value": 4
          },
          
          {
            "name": "performance.fps",
            "value": 54
          },
          {
            "name": "performance.psi",
            "value": 3624
          }
        ]}
]}]

  },
  "responseCode": 0,
  "responseMsg": ""
}

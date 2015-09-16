To  use geoJoin (join on geometry) you must index in your object the boundary box of the geom:
(Top left X,Top left Y,width,height) with column name "joincolumn",
Important! :the geojoin is only first filter, so you must use another dll in your code to check if the geometry is overlap (i use nts).

GET _geojoin/
{
      
    "first_query": {
  "filtered": {
      "query": {
          "match_all": {}         
      }}},
      "first_index": "join",
    "second_index": "join",
    "second_query": {
  "filtered": {
      "query": {
          "match_all": {}         
      }
      }},
"return_limit":"5"
,"parallel":2,
"range":5
  }

example for regular join (date,string,int):
GET _join/
{
      
    "first_query": { //first query only filtered query.
  "filtered": {
      "query": {
          "match_all": {}         
      }}},
      "first_index": "join",//join name
    "second_index": "join",
    "second_query": {
  "filtered": {
      "query": {
          "match_all": {}         
      }
      }},
"query_field":[{"firstcolumn":"firstColumnName","secondcolumn":"secondColumnName"}],//field n
"return_limit":"5",//how match to return
"parallel":2,
"sort":true //to use sort join
  }
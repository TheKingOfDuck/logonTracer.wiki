# 安装neo4j

```
cd neo4j
./bin/neo4j start
```

# 下载logonTracer

```
##下载logontracer
git clone https://github.com/TheKingOfDuck/logonTracer.git
cd logonTracer
python3.7 -m pip install -r requirements.txt
##导入日志
python3.7 logontracer.py -x /Users/CoolCat/tmep/logs.xml   //导入xml格式
python3.7 logontracer.py -e /Users/CoolCat/tmep/logs.evtx  //导入evtx格式
##运行logontracer
python3.7 logontracer.py -r -o 8080 -u neo4j -p 27958875 -s 127.0.0.1 
```

第一次打开页面会很慢 耐心等待。
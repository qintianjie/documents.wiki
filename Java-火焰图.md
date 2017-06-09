参考: https://medium.com/netflix-techblog/java-in-flames-e763b3d32166   
1. Linux  确认 perf 命令OK   
2. JDK Version  > 1.8.60-b19   
3. get perf-map-agent   
```
git clone --depth=1 https://github.com/jrudolph/perf-map-agent
cd perf-map-agent
cmake .
make
```
这里会生成一个out目录及相关文件
4. get FlameGraph
```
git clone --depth=1 https://github.com/brendangregg/FlameGraph
```
5. (可选) 调整 FlameGraph 里 perl 脚本位置，方便测试用，后续可以考虑放在PATH或者全路径上。
```
cp FlameGraph/stackcollapse-perf.pl  perf-map-agent/out
cp FlameGraph/flamegraph.pl  perf-map-agent/out
```
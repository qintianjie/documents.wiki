# Coprocessor Sample
### Jar 准备
```
--Java
package com.colorcc.hbase.phoenix;

import java.io.IOException;

import org.apache.hadoop.hbase.CoprocessorEnvironment;
import org.apache.hadoop.hbase.client.Durability;
import org.apache.hadoop.hbase.client.Put;
import org.apache.hadoop.hbase.coprocessor.BaseRegionObserver;
import org.apache.hadoop.hbase.coprocessor.ObserverContext;
import org.apache.hadoop.hbase.coprocessor.RegionCoprocessorEnvironment;
import org.apache.hadoop.hbase.regionserver.Region;
import org.apache.hadoop.hbase.regionserver.RegionServerServices;
import org.apache.hadoop.hbase.regionserver.wal.WALEdit;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.google.gson.Gson;

public class SecondaryIndexBaseRegionObserver extends BaseRegionObserver {
	private static final Logger logger = LoggerFactory.getLogger(SecondaryIndexBaseRegionObserver.class);
	
	RegionCoprocessorEnvironment env;

	@Override
	public void start(CoprocessorEnvironment e) throws IOException {
		logger.info("===================> SecondaryIndexBaseRegionObserver start ...");
		super.start(e);
		env = (RegionCoprocessorEnvironment) e;
		RegionServerServices rss = env.getRegionServerServices();
		Region region = env.getRegion();
		String regionNameAsString = region.getRegionInfo().getRegionNameAsString();
		System.out.println("======> " + regionNameAsString + ", rss: " + rss.getServerName());
	}

	@Override
	public void stop(CoprocessorEnvironment e) throws IOException {
		super.stop(e);
	}

	@Override
	public void prePut(ObserverContext<RegionCoprocessorEnvironment> e, Put put, WALEdit edit, Durability durability) throws IOException {
		logger.info("===================> SecondaryIndexBaseRegionObserver prePut ...");
		super.prePut(e, put, edit, durability);
		System.out.println("pre haha ...");
	}

	@Override
	public void postPut(ObserverContext<RegionCoprocessorEnvironment> e, Put put, WALEdit edit, Durability durability) throws IOException {
		env = e.getEnvironment();
		String startKey = new String(env.getRegionInfo().getStartKey());
		logger.info("===================> SecondaryIndexBaseRegionObserver postPut. startKey: " + startKey + ", content: " + new Gson().toJson(put));
		super.postPut(e, put, edit, durability);
		
		
		
		System.out.println("post haha ...");
		
	}
	
}
```
打成Jar   
上传到 HBase lib. 例如： /opt/service/hbase/lib,  如是集群，需分发到每一台 HBase lib 里  

### 基本配置
```
--hbase shell

create 'copro_test'  'cf1', 'cf2'
disable 'copro_test'
alter 'copro_test', METHOD=>'table_tt', 'coprocessor' => '|com.colorcc.hbase.phoenix.SecondaryIndexBaseRegionObserver ||'
enable 'copro_test'
```

### 验证
```
--hbase shell

put 'copro_test', 'r001', 'cf1:a', 'cf1av'
```
###  日志
```
-- Linux shell
qtj@qtj004 /opt/dev/service/hbase $grep -r startKey logs/*

logs/hbase-qtj-regionserver-qtj004.out:46944 [RpcServer.FifoWFPBQ.default.handler=29,queue=2,port=16020] INFO  com.colorcc.hbase.phoenix.SecondaryIndexBaseRegionObserver  - ===================> SecondaryIndexBaseRegionObserver postPut. startKey: , content: {"row":[114,48,48,50],"ts":9223372036854775807,"durability":"USE_DEFAULT","familyMap":{"[B@3dfb90db":[{"bytes":[0,0,0,20,0,0,0,5,0,4,114,48,48,50,3,99,102,49,97,0,0,1,94,40,88,-49,50,4,99,102,49,97,118],"offset":0,"length":33,"seqId":32}]}}
logs/hbase-qtj-regionserver-qtj004.out:3337185 [RpcServer.FifoWFPBQ.default.handler=29,queue=2,port=16020] INFO  com.colorcc.hbase.phoenix.SecondaryIndexBaseRegionObserver  - ===================> SecondaryIndexBaseRegionObserver postPut. startKey: , content: {"row":[114,48,48,50],"ts":9223372036854775807,"durability":"USE_DEFAULT","familyMap":{"[B@72bab62":[{"bytes":[0,0,0,20,0,0,0,5,0,4,114,48,48,50,3,99,102,49,97,0,0,1,94,40,-117,3,-31,4,99,102,49,97,118],"offset":0,"length":33,"seqId":33}]}}
logs/hbase-qtj-regionserver-qtj004.out:3358508 [RpcServer.FifoWFPBQ.default.handler=29,queue=2,port=16020] INFO  com.colorcc.hbase.phoenix.SecondaryIndexBaseRegionObserver  - ===================> SecondaryIndexBaseRegionObserver postPut. startKey: , content: {"row":[114,48,48,51],"ts":9223372036854775807,"durability":"USE_DEFAULT","familyMap":{"[B@41521852":[{"bytes":[0,0,0,20,0,0,0,5,0,4,114,48,48,51,3,99,102,49,97,0,0,1,94,40,-117,87,44,4,99,102,49,97,118],"offset":0,"length":33,"seqId":34}]}}
```
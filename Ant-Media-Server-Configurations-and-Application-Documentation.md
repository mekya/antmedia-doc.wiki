The Ant Media Server configurations can be made directly from the files as well as through the management console. Configurations int the file are more detailed.

| Setting                                                                                      	| Description                                                     	|
|----------------------------------------------------------------------------------------------	|-----------------------------------------------------------------	|
| policy.host                                                                                  	| This is policy host <br> Ex. 56.17.244.124                           	|
| policy.port                                                                                  	| This is policy port. If you use this, port should open. Ex. 843 	|
| server.name                                                                                  	|                                                                 	|
| server.licence_key                                                                           	|                                                                 	|
| server.market_build                                                                          	|                                                                 	|
| server.heartbeatEnabled                                                                      	|                                                                 	|
| server.kafka_brokers                                                                         	|                                                                 	|
| server.cpu_limit                                                                             	|                                                                 	|
| server.min_free_ram                                                                          	|                                                                 	|
| logLevel                                                                                     	|                                                                 	|
| useGlobalIp                                                                                  	|                                                                 	|
| http.host                                                                                    	|                                                                 	|
| http.port                                                                                    	|                                                                 	|
| https.port                                                                                   	|                                                                 	|
| http.URIEncoding                                                                             	|                                                                 	|
| http.max_keep_alive_requests                                                                 	|                                                                 	|
| http.max_threads                                                                             	|                                                                 	|
| http.acceptor_thread_count                                                                   	|                                                                 	|
| http.processor_cache                                                                         	|                                                                 	|
| rtmp.host                                                                                    	|                                                                 	|
| rtmp.port                                                                                    	|                                                                 	|
| rtmp.io_threads                                                                              	|                                                                 	|
| rtmp.send_buffer_size                                                                        	|                                                                 	|
| rtmp.receive_buffer_size                                                                     	|                                                                 	|
| rtmp.ping_interval                                                                           	|                                                                 	|
| rtmp.max_inactivity                                                                          	|                                                                 	|
| rtmp.max_handshake_time                                                                      	|                                                                 	|
| rtmp.tcp_nodelay                                                                             	|                                                                 	|
| rtmp.tcp_keepalive                                                                           	|                                                                 	|
| rtmp.default_server_bandwidth                                                                	|                                                                 	|
| rtmp.default_client_bandwidth                                                                	|                                                                 	|
| rtmp.client_bandwidth_limit_type                                                             	|                                                                 	|
| rtmp.bandwidth_detection                                                                     	|                                                                 	|
| rtmp.encoder_base_tolerance                                                                  	|                                                                 	|
| rtmp.encoder_drop_live_future                                                                	|                                                                 	|
| rtmp.traffic_class                                                                           	|                                                                 	|
| rtmp.backlog                                                                                 	|                                                                 	|
| rtmp.thoughput_calc_interval                                                                 	|                                                                 	|
| rtmp.default_acceptor                                                                        	|                                                                 	|
| rtmp.initial_pool_size                                                                       	|                                                                 	|
| rtmp.max_pool_size                                                                           	|                                                                 	|
| rtmp.max_processor_pool_size                                                                 	|                                                                 	|
| rtmp.executor_keepalive_time                                                                 	|                                                                 	|
| mina.logfilter.enable                                                                        	|                                                                 	|
| rtmp.scheduler.pool_size                                                                     	|                                                                 	|
| rtmp.deadlockguard.sheduler.pool_size                                                        	|                                                                 	|
| rtmp.executor.core_pool_size                                                                 	|                                                                 	|
| rtmp.executor.max_pool_size                                                                  	|                                                                 	|
| rtmp.executor.queue_capacity                                                                 	|                                                                 	|
| rtmp.executor.queue_size_to_drop_audio_packets                                               	|                                                                 	|
| rtmp.max_handling_time                                                                       	|                                                                 	|
| rtmp.channel.initial.capacity                                                                	|                                                                 	|
| rtmp.channel.concurrency.level                                                               	|                                                                 	|
| rtmp.stream.initial.capacity                                                                 	|                                                                 	|
| rtmp.stream.concurrency.level                                                                	|                                                                 	|
| rtmp.pending.calls.initial.capacity                                                          	|                                                                 	|
| rtmp.stream.concurrency.level                                                                	|                                                                 	|
| rtmp.pending.calls.initial.capacity                                                          	|                                                                 	|
| rtmp.pending.calls.concurrency.level                                                         	|                                                                 	|
| rtmp.reserved.streams.initial.capacity                                                       	|                                                                 	|
| rtmp.reserved.streams.concurrency.level                                                      	|                                                                 	|
| rtmp.max_packet_size                                                                         	|                                                                 	|
| #RTMPS                                                                                       	|                                                                 	|
| rtmps.host                                                                                   	|                                                                 	|
| rtmps.port                                                                                   	|                                                                 	|
| rtmps.ping_interval                                                                          	|                                                                 	|
| rtmps.max_inactivity                                                                         	|                                                                 	|
| rtmps.max_keep_alive_requests                                                                	|                                                                 	|
| rtmps.max_threads                                                                            	|                                                                 	|
| rtmps.acceptor_thread_count                                                                  	|                                                                 	|
| rtmps.processor_cache                                                                        	|                                                                 	|
| # RTMPS Key and Trust store parameters                                                       	|                                                                 	|
| rtmps.keystorepass                                                                           	|                                                                 	|
| rtmps.keystorefile                                                                           	|                                                                 	|
| rtmps.truststorepass                                                                         	|                                                                 	|
| rtmps.truststorefile                                                                         	|                                                                 	|
| # RTMPT                                                                                      	|                                                                 	|
| rtmpt.host                                                                                   	|                                                                 	|
| rtmpt.port                                                                                   	|                                                                 	|
| rtmpt.ping_interval                                                                          	|                                                                 	|
| rtmpt.max_inactivity                                                                         	|                                                                 	|
| rtmpt.max_handshake_time                                                                     	|                                                                 	|
| rtmpt.max_keep_alive_requests                                                                	|                                                                 	|
| rtmpt.max_threads                                                                            	|                                                                 	|
| rtmpt.acceptor_thread_count                                                                  	|                                                                 	|
| rtmpt.processor_cache                                                                        	|                                                                 	|
| rtmpt.encoder_base_tolerance                                                                 	|                                                                 	|
| rtmpt.encoder_drop_live_future                                                               	|                                                                 	|
| # better setting for streaming media                                                         	|                                                                 	|
| rtmpt.target_reponse_size                                                                    	|                                                                 	|
| # best setting for small messages or shared objects                                          	|                                                                 	|
| #rtmpt.target_reponse_size                                                                   	|                                                                 	|
| # max incoming messages to process at a time. the most that FP appears to send is 166        	|                                                                 	|
| rtmpt.max_in_msg_process                                                                     	|                                                                 	|
| # max time in millis that we will wait when offering data to the in or out queue             	|                                                                 	|
| rtmpt.max_queue_offer_time                                                                   	|                                                                 	|
| # max offer attempts                                                                         	|                                                                 	|
| rtmpt.max_queue_offer_attempts                                                               	|                                                                 	|
| # Debug proxy (needs to be activated in red5-core.xml)                                       	|                                                                 	|
| proxy.source_host                                                                            	|                                                                 	|
| proxy.source_port                                                                            	|                                                                 	|
| proxy.destination_host                                                                       	|                                                                 	|
| proxy.destination_port                                                                       	|                                                                 	|
| # JMX                                                                                        	|                                                                 	|
| jmx.rmi.host                                                                                 	|                                                                 	|
| jmx.rmi.port                                                                                 	|                                                                 	|
| jmx.rmi.sport                                                                                	|                                                                 	|
| jmx.rmi.port.remoteobjects                                                                   	|                                                                 	|
| jmx.keystorepass                                                                             	|                                                                 	|
| jmx.mina.monitor.enable                                                                      	|                                                                 	|
| jmx.mina.poll.interval                                                                       	|                                                                 	|
| # Whether to always create the registry in-process, not attempting to                        	|                                                                 	|
| # locate an existing registry at the specified port. Set to "true" in order                  	|                                                                 	|
| # to avoid the overhead of locating an existing registry when you always intend              	|                                                                 	|
| # to create a new registry in any case.                                                      	|                                                                 	|
| jmx.registry.create                                                                          	|                                                                 	|
| # Whether or not the MBeanServerFactoryBean should attempt to locate a running               	|                                                                 	|
| # MBeanServer before creating one                                                            	|                                                                 	|
| jmx.reuse.existing.server                                                                    	|                                                                 	|
| # Whether to register the MBeanServer with the MBeanServerFactory, making it                 	|                                                                 	|
| # available through MBeanServerFactory.findMBeanServer()                                     	|                                                                 	|
| jmx.register.factory                                                                         	|                                                                 	|
| # Whether any threads started for the JMXConnectorServer should be started as daemon threads 	|                                                                 	|
| jmx.daemon                                                                                   	|                                                                 	|
| # Whether the JMXConnectorServer should be started in a separate thread                      	|                                                                 	|
| jmx.threaded                                                                                 	|                                                                 	|
| # Server properties                                                                          	|                                                                 	|
| # max events to send in a single update                                                      	|                                                                 	|
| so.max.events.per.update                                                                     	|                                                                 	|
| so.scheduler.pool_size                                                                       	|                                                                 	|
| keyframe.cache.entry.max                                                                     	|                                                                 	|
| war.deploy.server.check.interval                                                             	|                                                                 	|
| fileconsumer.delayed.write                                                                   	|                                                                 	|
| fileconsumer.queue.size                                                                      	|                                                                 	|
| subscriberstream.buffer.check.interval                                                       	|                                                                 	|
| subscriberstream.underrun.trigger                                                            	|                                                                 	|
| broadcaststream.auto.record                                                                  	|                                                                 	|
| #mp4 and hls auto record                                                                     	|                                                                 	|
| broadcastream.auto.record.mp4                                                                	|                                                                 	|
| broadcastream.auto.record.hls                                                                	|                                                                 	|
| #cluster db properties                                                                       	|                                                                 	|
| clusterdb.host                                                                               	|                                                                 	|
| clusterdb.user                                                                               	|                                                                 	|
| clusterdb.password                                                                           	|                                                                 	|
### Settings File Under Applications

These settings are set for each applications and stored in the file <AMS_DIR>/webapps/<AppName>/WEB_INF/red5-web.properties.

The table below summarises the available settings. Some settings don’t have to be in the file but some of them are mandatory. Mandatory settings are marked with. Default values are also available near the settings name as *italic. If you don’t add the settings in the file then AMS works with default values.

|                             Setting                            	|                                                                                                 Description                                                                                                	|
|:--------------------------------------------------------------	|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| settings.mp4MuxingEnabled *(false)*                            	| If it is set true then a .mp4 file is created into <APP_DIR>/streams directory.                                                                                                                            	|
| settings.addDateTimeToMp4FileName *(false)*                    	| Date and time are added to created .mp4 file name.                                                                                                                                                         	|
| settings.encoderSettingsString                                 	| This must be set for adaptive streaming.If it is empty SFU mode will be active in WebRTCAppEE. video height, video bitrate, and audio bitrate are set as an example. Ex. 480,300000,96000,360,200000,64000 	|
| settings.hlsMuxingEnabled *(true)*                             	| If it is set true then HLS files are created into <APP_DIR>/streams and HLS playing is enabled.                                                                                                            	|
| settings.hlsListSize                                           	| Set the maximum number of playlist entries. If 0 the list file will contain all the segments.                                                                                                              	|
| settings.hlsTime                                               	| Target segment length in seconds. Segment will be cut on the next key frame after this time has passed.                                                                                                    	|
| settings.deleteHLSFilesOnEnded *(true)*                        	| If it is set then created segment files will be deleted after streaming.                                                                                                                                   	|
| settings.hlsPlayListType                                       	| *event:* Forces hls_list_size to 0; the playlist can only be appended to. *vod:* Forces hls_list_size to 0; the playlist must not change.                                                                  	|
| settings.webRTCEnabled *(false)*                               	| If it is set true then WebRTC playing is enabled.                                                                                                                                                          	|
| settings.listenerHookURL                                       	| You must set this to subscribe some event notifications. For detailes check: https://antmedia.io/webhook-integration/                                                                                      	|
| settings.acceptOnlyStreamsInDataStore *(false)*                	| If it is set true you cannot start publishing unless you add the stream id to the database. You can add stream id by REST API.                                                                             	|
| settings.tokenControlEnabled *(false)*                         	| This enables token control. Check for details: https://antmedia.io/secure-video-streaming/                                                                                                                 	|
| tokenHashSecret                                                	| The key that used in hash generation for hash based access control.                                                                                                                                        	|
| settings.hashControlPublishEnabled *(false)*                   	| If it is set true then hash based access control enabled for publishing.                                                                                                                                   	|
| settings.hashControlPlayEnabled *(false)*                      	| If it is set true then hash based access control enabled for playing.                                                                                                                                      	|
| facebook.clientId                                              	| This is client id provided by Facebook to broadcast streams to Facebook.                                                                                                                                   	|
| facebook.clientSecret                                          	| Secret key for the client id above.                                                                                                                                                                        	|
| periscope.clientId                                             	| This is client id provided by Periscope to broadcast streams to Periscope.                                                                                                                                 	|
| periscope.clientSecret                                         	| Secret key for the client id above.                                                                                                                                                                        	|
| youtube.clientId                                               	| This is client id provided by YouTube to broadcast streams to YouTube.                                                                                                                                     	|
| youtube.clientSecret                                           	| Secret key for the client id above.                                                                                                                                                                        	|
| settings.vodFolder                                             	| Determines the directory to store VOD files.                                                                                                                                                               	|
| settings.stalkerDBServer                                       	| Database host address of IP TV Ministra platform.                                                                                                                                                          	|
| settings.stalkerDBUsername                                     	| Database user name of IP TV Ministra platform.                                                                                                                                                             	|
| settings.stalkerDBPassword                                     	| Database password of IP TV Ministra platform.                                                                                                                                                              	|
| settings.objectDetectionEnabled *(false)*                      	| If it is set true then object detection algorithm is run for streaming video.                                                                                                                              	|
| settings.createPreviewPeriod *(5000)*                          	| This determines the period (milliseconds) of preview (png) file creation. This file is created into <APP_DIR>/preview directory.                                                                           	|
| settings.previewHeight *(480)*                                 	| Determines the hight of preview file.                                                                                                                                                                      	|
| settings.previewOverwrite                                      	| If it is set true and new stream starts with the same id, preview of the new one overrites the previous file. If it is false previous file saved with a suffix.                                            	|
| settings.streamFetcherBufferTime *(0)*                         	| Buffering time for fetched streams from external sources. 0 means no buffer.                                                                                                                               	|
| settings.streamFetcherRestartPeriod *(0)*                      	| Restart time for fetched streams from external sources.                                                                                                                                                    	|
| settings.muxerFinishScript                                     	| Bash script file path will be called after stream finishes.                                                                                                                                                	|
| settings.webRTCFrameRate *(20)*                                	| Determines the frame rate of video publishing to the WebRTC players.                                                                                                                                       	|
| settings.webrtc.portRangeMin *(0)*                             	| Determines the minimum port number for WebRTC connection.                                                                                                                                                  	|
| settings.webrtc.portRangeMax *(0)*                             	| Determines the maximum port number for WebRTC connection.                                                                                                                                                  	|
| settings.webrtc.stunServerURI *(stun:stun.l.google.com:19302)* 	| Stun server uri used for WebRTC signalling. You can check: https://antmedia.io/learn-webrtc-basics-components/                                                                                             	|
| settings.webrtc.tcpCandidateEnabled *(true)*                   	| If it is set true then TCP candidates can be used for WebRTC connection. If it is false only UDP port wil be used.                                                                                         	|
| settings.encoding.encoderName                                  	| Can be h264_nvenc or libx264. If you set h264_nvenc but it cannot be opened then libx264 will be used.                                                                                                     	|
| settings.encoding.preset                                       	| Please check https://trac.ffmpeg.org/wiki/Encode/H.264                                                                                                                                                     	|
| settings.encoding.profile                                      	| Please check https://trac.ffmpeg.org/wiki/Encode/H.264                                                                                                                                                     	|
| settings.encoding.level                                        	| Please check https://trac.ffmpeg.org/wiki/Encode/H.264                                                                                                                                                     	|
| settings.encoding.rc                                           	| Please check https://trac.ffmpeg.org/wiki/Encode/H.264                                                                                                                                                     	|
| settings.encoding.specific                                     	| Specific settings for selected encoder. For libx264 please check https://trac.ffmpeg.org/wiki/Encode/H.264                                                                                                 	|
| settings.remoteAllowedCIDR                                     	| Allowed IP addresses to reach REST API. It must be in CIDR format as a.b.c.d/x                                                                                                                             	|
| db.app.name                                                    	| Application name such as LiveApp, WebRTCApp etc.                                                                                                                                                           	|
| db.name                                                        	| Database name for the application.                                                                                                                                                                         	|
| db.type                                                        	| Can be mongodb or mapdb                                                                                                                                                                                    	|
| db.host                                                        	| Meaningful for MongoDB. It is the host address of MongoDB as `<mongo_host>:27017` or Mongo Replica Set as `<mongo_host>:27017/?replicaSet=<replication_name>`                                              	|
| db.user                                                        	| MongoDB user name. Left as blank if no user credentials.                                                                                                                                                   	|
| db.password                                                    	| MongoDB password. Left as blank if no user credentials.                                                                                                                                                    	|
| webapp.dbName                                                  	| no need this setting                                                                                                                                                                                       	|
| webapp.contextPath                                             	| no need this setting                                                                                                                                                                                       	|
| webapp.virtualHosts                                            	| always *                                                                                                                                                                                                   	|
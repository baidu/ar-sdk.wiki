```java
    
    /**
     * 授权失败
     */
    public static final int MSG_AUTH_FAIL = 1111;
    /**
     * 在开始请求时发现没有网络
     */
    public static final int MSG_NO_NETWORK_FOR_START_QUERY_RES = 2299;

    /**
     * 开始查询资源
     */
    public static final int MSG_ON_QUERY_RESOURCE = 2300;

    /**
     * 资源查询出错
     */
    public static final int MSG_ON_QUERY_RESOURCE_ERROR = 2301;

    /**
     * SDK版本过低
     */
    public static final int MSG_ON_SDK_VERSION_LOW = 1801;

    /**
     * 查询资源, 服务端返回错误信息
     */
    public static final int MSG_ON_QUERY_RESOURCE_ERROR_SERVER = 1802;

    /**
     * 设备不支持AR
     */
    public static final int IMSG_DEVICE_NOT_SUPPORT = 30001;

    /**
     * 下载资源, 网络未连接
     */
    public static final int MSG_NO_NETWORK_FOR_DOWNLOAD_RES = 30002;

    /**
     * 开始下载so文件
     */
    public static final int MSG_ON_DOWNLOAD_SO = 2302;

    /**
     * 下载so库文件出错
     */
    public static final int MSG_ON_DOWNLOAD_SO_ERROR = 2303;

    /**
     * 开始下载资源
     */
    public static final int MSG_ON_DOWNLOAD_RES = 23031;

    /**
     * 资源下载成功
     */
    public static final int MSG_ON_DOWNLOAD_RES_SUCCESS = 2304;

    /**
     * 资源下载出错
     */
    public static final int MSG_ON_DOWNLOAD_RES_ERROR = 2305;

    public static final String SMSG_NO_NETWORK = "no network!";

    public static final int IMSG_LUA_MSG_OUT = 1001;

    // 资源加载模块占用1100--1199字段，其他模块勿用
    public static final int IMSG_SO_LOAD_SUCCESS = 1201;
    public static final String SMSG_SO_LOAD_SUCCESS = "so load success!";
    public static final int IMSG_SO_LOAD_FAILED = 1202;
    public static final String SMSG_SO_LOAD_FAILED = "so load failed!";

    /**
     * 解析资源错误
     */
    public static final int MSG_ON_PARSE_RESOURCE_UNZIP_ERROR = 4202;
    /**
     * 解析资源json错误
     */
    public static final int MSG_ON_PARSE_RESOURCE_JSON_ERROR = 4203;

    /**
     * recg error
     */
    public static final int IMSG_RECGAR_TOAST_ERROR = 1401;
    public static final int IMSG_RECGAR_NETWORT_ERROR = 1402;
    public static final String SMSG_RECGAR_NETWORT_ERROR = "recg ar network error!";
    public static final int IMSG_CLOUDAR_TOAST_ERROR = 1403;

    /**
     * recg inited
     */
    public static final int IMSG_ON_DEVICE_IR_START = 1806;
    public static final String SMSG_ON_DEVICE_IR_START = " recg inited!";

    /**
     * recg inited
     */
    public static final int IMSG_CLORD_ID_START = 1807;
    public static final String SMSG_CLORD_ID_START = " recg inited!";

    /**
     * track 模型消失
     */
    public static final int IMSG_TRACK_MODEL_NOT_SHOWING = 1808;
    public static final String SMSG_TRACK_MODEL_DISAPPEAR = " track model disapper!";

    /**
     * 隐藏模型消息信息
     */
    public static final int IMSG_TRACK_HIDE_LOST_INFO = 1880;
    /**
     * track 模型显示
     */
    public static final int IMSG_TRACK_MODEL_APPEAR = 1809;
    public static final String SMSG_TRACK_MODEL_APPEAR = " track model disapper!";
    /**
     * slam 模型消失
     */
    public static final int IMSG_SLAM_MODEL_DISAPPEAR = 1810;
    public static final String SMSG_SLAM_MODEL_DISAPPEAR = " slam model disapper!";

    /**
     * imu 模型消失
     */
    public static final int IMSG_IMU_MODEL_DISAPPEAR = 1811;
    public static final String SMSG_IMU_MODEL_DISAPPEAR = " imu model disapper!";

    /**
     * 2D算法跟踪丢失
     */
    public static final int IMSG_TRACK_LOST = 1812;
    public static final String SMSG_TRACK_LOST = " track lost!";

    /**
     * 2D算法跟踪成功
     */
    public static final int IMSG_TRACK_FOUND = 1813;
    public static final String SMSG_TRACK_FOUND = " track found!";

    /**
     * 跟踪距离过远
     */
    public static final int IMSG_TRACK_DISTANCE_TOO_FAR = 1814;
    public static final String SMSG_TRACK_DISTANCE_TOO_FAR = " track distance too far!";
    /**
     * 跟踪距离过近
     */
    public static final int IMSG_TRACK_DISTANCE_TOO_NEAR = 1815;
    public static final String SMSG_TRACK_DISTANCE_TOO_NEAR = " track distance too NEAR!";
    /**
     * 跟踪距离正常
     */
    public static final int IMSG_TRACK_DISTANCE_NORMAL = 1816;
    public static final String SMSG_TRACK_DISTANCE_NORMAL = " track distance normal!";

    /**
     * 引擎模型加载完毕
     */
    public static final int IMSG_MODEL_LOADED = 1817;
    public static final String SMSG_MODEL_LOADED = "model loaded!";

    /**
     * 截图成功
     */
    public static final int IMSG_SAVE_PICTURE = 2000;
    public static final String SMSG_SAVE_PICTURE = " take picture success!";
    /**
     * 录制成功
     */
    public static final int IMSG_SAVE_VIDEO = 2001;
    public static final String SMSG_SAVE_VIDEO = " record stop success!";

    /**
     * 初始化提示信息
     */
    public static final int IMSG_TRACKED_TIPS_INFO = 40001;

    /**
     * track 触发图
     */
    public static final int IMSG_TRACKED_TARGET_BITMAP_RES = 40002;

    /**
     * 模型显示
     */
    public static final int IMSG_MODE_SHOWING = 2101;
    public static final String SMSG_MODE_SHOWING = " mode showing";

    /**
     * 模型隐藏
     */
    public static final int MSG_ID_TRACK_MODEL_CAN_DISAPPEARING = 2104;
    public static final String SMSG_TRACK_MODEL_CAN_DISAPPEARING = " track model can disappearing";

    /**
     * case推荐切换消息
     */
    public static final int MSG_ON_CREATE_CASE_START = 2200;
    public static final int MSG_ON_CREATE_CASE_END = 2201;

    /**
     * 分步加载batch下载失败重试
     */
    public static final int MSG_ON_LOAD_BATCH_RETRY = 2600;

    /**
     * track
     */
    public static final int MSG_ID_TRACK_MSG_ID_TRACK_LOST = 2105;
    public static final String SMSG_TRACK_MSG_ID_TRACK_LOST = " track msg id track lost";

    public static final int IMSG_CLOUDAR_RECG_RESULT = 2106;

    /**
     * 打开url
     */
    public static final int MSG_OPEN_URL = 2501;
    /**
     * 分享
     */
    public static final int MSG_SHARE = 2502;

    /**
     * 用于lua控件ui的消息
     */
    public static final int MSG_UI_SHOW_TITLE_AND_CAPTURE_GROUP_ICON = 100;
    public static final int MSG_UI_HIDE_ITLE_AND_CAPTURE_GROUP_ICON = 101;
    public static final int MSG_UI_SHOW_TITLE_ICONS = 102;
    public static final int MSG_UI_HIDE_TITLE_ICONS = 103;
    public static final int MSG_UI_SHOW_CAPTURE_GROUP = 110;
    public static final int MSG_UI_HIDE_CAPTURE_GROUP = 111;

    // 本地识图的消息
    /**
     * 本地识图 识别结果
     */
    public static final int MSG_ON_DEVICE_IR_RESULT = 2503;

    /**
     * 下载so库文件出错
     */
    public static final int IMSG_SO_DOWNLOAD_ERROR = 1803;
    public static final String SMSG_SO_DOWNLOAD_ERROR = "so file download error!";
    /**
     * 资源查询出错
     */
    public static final int IMSG_QUERY_RES_ERROR = 1804;
    public static final String SMSG_QUERY_RES_ERROR = "query res error!";
    /**
     * 资源下载出错
     */
    public static final int IMSG_DOWNLOAD_RES_ERROR = 1805;
    public static final String SMSG_DOWNLOAD_RES_ERROR = "download res error!";

    /**
     * 本地资源不存在
     */
    public static final int IMSG_LOCAL_RES_NOT_EXIST = 1818;
    public static final String SMSG_LOCAL_RES_NOT_EXIST = "local res not exist!";

    /**
     * 在开始请求时 当前是手机流量
     */
    public static final int MSG_MOBILE_NETWORK_FOR_START_QUERY_RES = 2504;

    /**
     * camera预览时 尺寸大小
     */
    public static final int MSG_CAMERA_SIZE = 2505;

    public static final int MSG_CAMERA_FRONT = 2506;

    public static final int MSG_CAMERA_BACK = 2507;

    public static final int MSG_VOLUME_CLOSE = 2508;
    public static final int MSG_VOLUME_OPEN = 2509;

    public static final int MSG_CONTAINMUSIC_SUPPORTFRONTCAMERA = 2510;

    /**
     * 切换前后摄像头控制消息
     */
    public static final int MSG_SWITCH_CAMERA = 2513;


    /**
     * 获取渲染视图尺寸信息
     */
    public static final int MSG_TYPE_RENDER_SIZE = 2520;

    /**
     * 网络未连接
     */
    public static final int IMSG_NO_NETWORK = 2511;

```

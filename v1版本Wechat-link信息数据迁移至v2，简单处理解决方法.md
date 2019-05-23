### 首先你应该两份数据tgdata.db的数据文件，
* 一份是v1的重命名`v1_tgdata.db`方便区别
* 一份是v2版的`tgdata.db`

### 使用sqlite工具（我使用的`SQLiteStudio`）打开两份数据
1. 将`v1_tgdata`的表复制到`tgdata`，会提示重命名，然后在每个表明前加上v1_前缀方便区别，复制完如下图
![image](https://user-images.githubusercontent.com/6993269/58238744-670e8e00-7d7a-11e9-824f-a655b94073e9.png)
2. 执行下面的SQL，通过`slave_chat_name`将v1和v2版本的`slave_chat_uid`关联起来放在临时表种
```sql
CREATE TABLE tmp_v2v1_slavechatinfo AS
SELECT v2.*,
       v1.slave_chat_uid AS v1_slave_chat_uid,
       v1.slave_chat_name AS v1_slave_chat_uid
FROM
  ( SELECT *
   FROM slavechatinfo
   WHERE slave_chat_name IN
       ( SELECT slave_chat_name
        FROM slavechatinfo
        GROUP BY slave_chat_name HAVING count(1) > 1 )
     AND slave_channel_id = 'blueset.wechat'
   UNION ALL SELECT *
   FROM slavechatinfo
   WHERE slave_chat_name NOT IN
       ( SELECT slave_chat_name
        FROM slavechatinfo
        GROUP BY slave_chat_name HAVING count(1) > 1 ) ) v2
JOIN v1_slavechatinfo v1 ON v2.slave_chat_name = v1.slave_chat_name;
```
2. 执行下面的SQL，利用上面的临时表关系，插入以前link过的关联信息表
```sql
INSERT INTO chatassoc
SELECT v1.id,
       'blueset.telegram ' || substr(v1.master_uid, 20) AS master_uid,
                              'blueset.wechat ' || tmp.slave_chat_uid AS slave_uid
FROM v1_chatassoc v1
JOIN tmp_v2v1_slavechatinfo tmp ON tmp.v1_slave_chat_uid = substr(slave_uid, 17);
```
3. 因为v2手动绑定和上面插入的v1绑定关系有重复，所以需要执行下面的SQL删除一下重复的
```sql
DELETE
FROM chatassoc
WHERE id IN
    ( SELECT max(id) AS id
     FROM chatassoc
     GROUP BY slave_uid HAVING count(1) > 1);
```
4. 结束
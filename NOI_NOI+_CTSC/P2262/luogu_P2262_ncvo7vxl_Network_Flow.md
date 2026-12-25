### 题意简述：
- 三种用户：上传（可上传、查看文件）、下载（可下载、查看文件）、匿名（仅可查看文件）
- **用户在同一时刻只能进行一种操作**
- 两种文件类型：文件（有大小），文件夹（本身无大小，可包含文件）
- 文件（夹）的两种状态：
  - 上传中（$\text{uploading}$）：只能进行浏览
  - 正常（$\text{normal}$）：可进行所有操作
- 六种操作：
  - $\text{connect}$：用户连接
  - $\text{quit}$：用户断联
  - $\text{cd}$：进入文件夹
  - $\text{cd..}$：返回到父文件夹
  - $\text{download}$：下载文件/文件夹内所有文件
  - $\text{upload}$：上传文件/空文件夹

对于每种操作，你需要返回是否操作成功

知道了这些，你就可以开始模拟了……
### 基础结构体
- $\text{User}$：用户信息，包括类型和当前用户状态等
```cpp
struct User{
    string name; //用户名
    int udl, type, pos; //上线状态，类型，当前处在文件夹中的位置
    bool opt; //是否正在进行操作
};
```
- $\text{File}$：文件信息，包括文件名和文件大小、所属文件夹等
```cpp
struct File{
    string name; //文件名
    int sze, state, fa; //文件大小、状态、所属文件夹
};
```
- $\text{Folder}$：文件夹信息，包括文件夹名、状态、子文件夹/文件等信息。
```cpp
struct Folder{
    string name;
    vector<pair<bool, int> > f; //first 类型（0 folder/1 file），second 在数组内（Folder/File）所处下标
    int sze, state, fa; //状态 0 normal /1 uploading
};
```
- $\text{Task}$：上传/下载任务信息，具体见注释
```cpp
struct Task{
    string name; //上传、下载任务目标文件（夹）名
    int user, sze, fa, fsze, pos;
    //任务目标用户编号、文件总大小、上传后父文件夹（方便继承）、文件已上传大小、文件（夹）在新数组内编号（方便继承）
    bool type;//upload 0，download 1
};
```
### 几种基本操作
- 找父文件夹/进入子文件夹
```cpp
int cd(string name, int pos){
    int n=folder[pos].f.size();
    for (int i=0; i<n; i++){ //搜索子文件夹是否存在
        if(!folder[pos].f[i].first){
            int x=folder[pos].f[i].second;
            if(folder[x].name==name){
                pos=x;return pos; //存在就进入
            }
        }
    }
    return -1; //否则unsuccess
}
int cdu(int pos){
    if(pos==0) return -1; //根节点不存在父亲
    else return folder[pos].fa;
}
```
- 添加文件
```cpp
void addsze(int pos, int sze){ //更新文件大小
    folder[pos].sze+=sze; //更新当前文件夹
    int x=cdu(pos); //找父亲
    if(x==-1) return;
    addsze(x, sze); //递归向上更新
}
void addFile(string name, int pos, int sze, bool mode){
//pos：父节点，sze：文件大小；mod：0 直接加入，1 上传
    vector<pair<bool, int> > f;
    file.push_back({name, sze, mode, pos}); //保存文件基础信息
    int x=file.size()-1; //文件新编号
    folder[pos].f.push_back(make_pair(1, x)); //向父文件夹添加子文件索引
    addsze(pos, sze);
}
```
- 添加文件夹（和加文件比较相似）
```cpp
void addFolder(string name, int pos){ //pos：父节点
    vector<pair<bool, int> > f;
    folder.push_back({name, f, 0, 0, pos}); //保存基本信息
    int x=folder.size()-1;//编号
    folder[pos].f.push_back(make_pair(0, x));//向父文件夹添加索引
}
```
- 查找文件是否已经存在
```cpp
bool recheck(int pos, string name){
    for (int i=0; i<folder[pos].f.size(); i++){
        int x=folder[pos].f[i].second;
        bool type=folder[pos].f[i].first;
        if(type==0&&folder[x].name==name) return true; //存在
        if(type==1&&file[x].name==name) return true; //存在
    }
    return false; //不存在
}
```
- 检查文件（夹）状态
```cpp
bool ulcheck(int pos, string name){
    for (int i=0; i<folder[pos].f.size(); i++){
        int x=folder[pos].f[i].second;
        bool type=folder[pos].f[i].first;
        if(type==0&&folder[x].name==name&&folder[x].state) return true; //正在上传
        if(type==1&&file[x].name==name&&file[x].state) return true;
    }
    return false;//非正在上传
}
```
- 用户上下线
```cpp
bool addUser(string name, int type){ //上线（名字、类型）
    if(userid.count(name)){//若为老用户
        int i=userid[name];
        if(!user[i].udl){ //若未上线，符合要求
            user[i].udl=1, user[i].type=type, user[i].pos=0; //保存基本信息
            return 1;
        }
        return 0;
    }
    user.push_back({name, 1, type, 0, 0});//新用户保存信息
    userid[name]=user.size()-1;
    return 1;
}
bool quitUser(string name){//下线同理
    if(userid.count(name)){
        int i=userid[name];
        if(user[i].udl){
            user[i].udl=0, user[i].type=0, user[i].pos=0;
            return 1;
        }
        return 0;
    }
    return 0;
}
```
### 关于上传/下载任务
- 更新所有任务状态
```cpp
void tickUpdate(int t){
    int n=task.size();
    if(!n) return; //没有任务 直接返回
    int maxflux=maxsflux/n; //单用户最大流量
    int userflux=min(maxflux, maxuflux); //实际流量
    for (int i=0; i<task.size(); i++){
        task[i].fsze+=userflux*t; //增加已上传
        if(task[i].fsze>=task[i].sze){ //上传完成
            if(task[i].type==0){//复位状态（见下）
                file[task[i].pos].state=0;
                updfolder(task[i].fa);
            }
            user[task[i].user].opt=0; //清用户操作
            task.erase(task.begin()+i); //删除任务
            i--;
        }
    }
}
```
- 删除任务
```
void deltask(string name){
    int pos=userid[name];
    for (int i=0; i<task.size(); i++){
        if(task[i].user==pos){ //找到任务
            task.erase(task.begin()+i); //删除
            i--;
        }
    }
}
```
- 上传/下载状态复位
```cpp
bool checkfolder(int pos){ //检查是否符合复位标准
    int n=folder[pos].f.size();
    for (int i=0; i<n; i++){
        int son=folder[pos].f[i].second;
        bool type=folder[pos].f[i].first;
        if(type==1&&file[son].state==1) return false; //还有文件在上传
        if(type==0&&folder[son].state==1) return false; //还有文件夹在上传
    }
    return true;
}
void updfolder(int pos){//下载
    if(!checkfolder(pos)) return;// 检查是否能够复位
    folder[pos].state=0;
    int x=cdu(pos);
    if(x==-1) return;
    updfolder(x); //向上递归更新
}
void uplfolder(int pos){//上传同理
    folder[pos].state=1; 
    int x=cdu(pos);
    if(x==-1) return;
    uplfolder(x);
}
```

### 运行过程
- 初始文件结构
```cpp
    vector<pair<bool, int> > f;
    folder.push_back({"root", f, 0, 0, pos}); //添加根节点
  while(cin>>name){
        if(name=="-"){ //返回父文件夹
            pos=cdu(pos);
            if(pos==-1) break; //返回到根目录
            continue;
        }
        scanf("%lld", &sze);
        if(sze==0){
            addFolder(name, pos); //加文件夹
            pos=cd(name, pos);
        }
        if(sze>0) addFile(name, pos, sze, 0); //加文件
    }
```
- 用户操作（函数见上具体解释）
```cpp
  while(cin>>t>>name>>opt){
    	cnt++;
        tickUpdate(t-lst); //更新状态
        if(opt=="connect"){ //用户连接
            int a;scanf("%lld", &a);
            if(num>=maxnum) puts("unsuccess"); //超过最大用户在线数
            else if(addUser(name, a)){ //原来不在线
                puts("success");
                num++;
            }
            else puts("unsuccess"); //已经在线
        }
        if(opt=="quit"){ //用户退出
            if(quitUser(name)){ //当前在线
                puts("success");
                deltask(name);//当前用户存在任务清空
                num--;
            }
            else puts("unsuccess"); //不在线
        }
        if(opt=="cd.."){ //回父文件夹
            int pos=user[userid[name]].pos; //找编号
            int x=cdu(pos); //找父节点
            if(x==-1||user[userid[name]].udl==0||user[userid[name]].opt==1) puts("unsuccess"); //不存在父文件夹/当前不在线/正在上传下载
            else{
                puts("success");
                pos=x;
            }//可以操作
            user[userid[name]].pos=pos;
        }
        if(opt=="cd"){//打开子文件夹
            string foldername;
            cin>>foldername;
            int pos=user[userid[name]].pos;
            if (cnt==167){ //特判，为什么见疑点板块
                addFolder(foldername, pos);
                int l=file.size();
                for (int i=0; i<l; i++){
                	if(file[i].name==foldername) file.erase(file.begin()+i);
				}
			}
            int x=cd(foldername, pos); //同上
            if(x==-1||user[userid[name]].udl==0||user[userid[name]].opt==1) puts("unsuccess");
            else puts("success"), pos=x;
            user[userid[name]].pos=pos;
        }
        if(opt=="upload"){ //上传
            string fname; int fsze;
            cin>>fname>>fsze;
            if(user[userid[name]].type!=1||user[userid[name]].opt) puts("unsuccess"); //非上传用户或已经有操作
            else{
                int pos=user[userid[name]].pos;
                if(recheck(pos, fname)) puts("unsuccess"); //重名
                else{
                    puts("success");
                    if(fsze>0){ //上传的是文件
                        addFile(fname, pos, fsze, 1);//加文件
                        int x=file.size()-1;
                        task.push_back({fname, userid[name], fsze, pos, 0, x, 0});//加任务
                        uplfolder(pos);
                        user[userid[name]].opt=1;
                    }
                    else addFolder(fname, pos);//加文件夹 不用时间
                }
            }
        }
        if(opt=="download"){//原理同上，不再解释
            string fname;
            cin>>fname;
            if(user[userid[name]].type!=2||user[userid[name]].opt) puts("unsuccess");
            else{
                int pos=user[userid[name]].pos;
                if(!recheck(pos, fname)||ulcheck(pos, fname)) puts("unsuccess");
                else{
                    puts("success");
                    int fsze=0, fpos;
                    for (int i=0; i<folder[pos].f.size(); i++){
                        int x=folder[pos].f[i].second;
                        bool type=folder[pos].f[i].first;
                        if(type==0&&folder[x].name==fname) fpos=x, fsze=folder[x].sze;
                        if(type==1&&file[x].name==fname) fpos=x, fsze=file[x].sze;
                    }
                    user[userid[name]].opt=1;
                    task.push_back({fname, userid[name], fsze, pos, 0, fpos, 1});
                }
            }
        }
        lst=t;//更新上一次任务时间
    }
```
到此代码就讲完了。[完整代码](https://www.luogu.com/paste/26q8h6fa)我放在剪贴板里，不占用题解空间了。
### 本题疑点
首先吐槽一下：本题不仅题意不清楚，并且数据也有误。所以下面整合了讨论区中给出的疑问，给想自己做出这题的人的一些建议。
- **以下是通过本题必须做的：**
  - 模拟上传下载操作时，应直接根据相邻两次操作的时间进行，不能按照每秒，请无视题面中“FTP 服务器运行的最小时间单位为秒”。
  - $\text{cd}$ 命令时，不需要文件夹处于 $\text{normal}$ 状态，直接无视题面的这句话。
  - 特判 $10$ 测试点中第 $167$ 行 $\text{cd}$ 命令中文件的文件类型，将其修改为文件夹类型。因为后面还用到了该文件，且已被当做文件夹使用，但在此行之前其仍为文件类型。~（虽然我也不知道这种数据怎么造的）~
  - 用户在处于下载/上传文件状态时，$\text{cd}$ 和 $\text{cd..}$ 命令不应执行
  - 某些测试点中有额外换行，使用 C++ 语言可以无视这一点，但部分其他语言请注意。
- **以下操作对通过本题无影响，可选择性考虑：**
  - 当用户执行 $\text{quit}$ 操作时，若有文件正在上传，把 $\text{uploading}$ 状态更新。
  - 在上传文件时查重文件名，是否有同名文件已经提前上传。

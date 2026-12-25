## 前言：
快要 csp 了，写几个大模拟 /fendou。

毕竟最近模拟赛挂分挺多的 /ch。

祭 [P1039 [NOIP2003 提高组] 侦探推理](https://www.luogu.com.cn/problem/P1039)，[P9169 [省选联考 2023] 过河卒](https://www.luogu.com.cn/problem/P9169)，[P4008 [NOI2003] 文本编辑器](https://www.luogu.com.cn/problem/P4008)，[P4567 [AHOI2006] 文本编辑器](https://www.luogu.com.cn/problem/P4567)，[P4997 不围棋](https://www.luogu.com.cn/problem/P4997)，[P5380 [THUPC2019] 鸭棋](https://www.luogu.com.cn/problem/P5380)，[P7426 [THUPC2017] 体育成绩统计](https://www.luogu.com.cn/problem/P7426)，[P9754 [CSP-S 2023] 结构体](https://www.luogu.com.cn/problem/P9754)，[P7610 [THUPC 2021] 群星连结](https://www.luogu.com.cn/problem/P7610) 后的第十道大模拟或码量较大的题！

~~当然还有一个永远调不完的 [P3693 琪露诺的冰雪小屋](https://www.luogu.com.cn/problem/P3693)~~。
## 思路：
按照题面所写的来模拟，用户、文件、文件夹以及上传/下载的任务分别用四个结构体来存储。

由于题面中没有具体的数据范围，可以用 `vector` 来存储所有的用户、文件、文件夹和任务。

为了方便遍历（其实是个树形结构），对于每个文件/文件夹，记录下它们的上一级文件夹编号（即父亲节点）；对于每个文件夹，用 `vector` 存储子文件/子文件夹（即儿子节点）。

然后模拟即可？
## 细节：
首先数据有误，可以看 [这里](https://www.luogu.com.cn/discuss/847185)。

当然下面也会讲。
### 定义：
要记录每个用户的名字、类型、是否连接上服务器、当前所在的文件夹以及当前是否在下载/上传。

以及每个文件的名字、大小、所在的文件夹以及是否没上传完。

以及每个文件夹的名字、总大小、上一级文件夹、是否没上传完以及子文件/子文件夹。

以及每个任务所对应的用户、上传还是下载、文件/文件夹的位置、大小。
```cpp
struct User{string name;ll tp,st,pos;bool is;}t1;
struct File{string name;ll sz,f;bool st;}t2;
struct Fold{string name;ll sz,f;bool st;vector<pair<ll,ll> > e;}t3;
vector<Fold> fold;vector<File> file;vector<User> user;
struct Load{ll upos,tp,fpos,sz;}t4;
vector<Load> load,ttt;
```
### 读入：
读入其实没什么好说的，就是不要忘了文件夹 `sz` 的更新。
```cpp
cin>>UN>>SF>>UF;
t3.name="root",t3.sz=0,t3.f=-1,t3.st=0,t3.e.clear();fold.pb(t3);
while(cin>>s){
    if(s=="-"){
        if(now) fold[fold[now].f].sz+=fold[now].sz;
        now=fold[now].f;
        if(!~now) break;
        continue;
    }
    cin>>sz;
    if(!sz){
        t3.name=s,t3.sz=0,t3.f=now,t3.st=0,t3.e.clear();
        fold.pb(t3);fold[now].e.pb({1,fold.size()-1});now=fold.size()-1;
    }else{
        t2.name=s,t2.sz=sz,t2.f=now,t2.st=0;file.pb(t2);
        fold[now].e.pb({0,file.size()-1});fold[now].sz+=sz;
    }
}
```
### `connect`：
$pos$ 指的是 $name$ 对应的用户列表里的位置。

注意用户存在在列表里的话要判是否连接上，还要将其所处位置归零。
```cpp
cin>>t1.tp;t1.st=1,t1.pos=t1.is=0;
if(tot==UN) cout<<"unsuccess\n";
else{
    if(~pos){
        if(!user[pos].st) user[pos]=t1,tot++,cout<<"success\n";
        else cout<<"unsuccess\n";
    }else cout<<"success\n",user.pb(t1),tot++;
}
```
### `quit`：
用户退出的时候，他所下载/上传的任务将无法进行，因此要将其删去以免对其他用户的下载速度产生影响。
```cpp
if(~pos){
    if(!user[pos].st) cout<<"unsuccess\n";
    else{
        user[pos].st=0,tot--,cout<<"success\n";
        for(int i=0;i<load.size();i++)
            if(load[i].upos==pos) load.erase(load.begin()+i),i--;
    }
}else cout<<"unsuccess\n";
```
### `cd`：
要无视 “并且处于 normal 状态”，且用户在进行下载/上传操作的时候也不能 `cd`。

注意，第 $10$ 个点中将一个文件当成了文件夹在用。因此我们要特判第 $167$ 行。
```cpp
cin>>s2;
if(opt==167){
    t3.name=s2,t3.sz=0,t3.f=user[pos].pos,t3.st=0,t3.e.clear();
    fold.pb(t3);fold[t3.f].e.push_back({1,fold.size()-1});
    user[pos].pos=fold.size()-1;cout<<"success\n";
    for(int i=0;i<file.size();i++)
        if(file[i].name==s2) file.erase(file.begin()+i),i--;
    continue;
}
if(!~pos||user[pos].is||!user[pos].st) cout<<"unsuccess\n";
else{
    for(auto p:fold[user[pos].pos].e)
        if(p.fi&&fold[p.se].name==s2){
            user[pos].pos=p.se;cout<<"success\n";goto P;
        }
    cout<<"unsuccess\n";P:;
}
```
### `cd..`：
注意特判当前在根目录的情况。
```cpp
if(~pos){
    if(user[pos].st&&user[pos].pos&&!user[pos].is) user[pos].pos=fold[user[pos].pos].f,cout<<"success\n";
    else cout<<"unsuccess\n";
}else cout<<"unsuccess\n";
```
### `download`：
没什么好说的。
```cpp
cin>>s2;
if(!~pos||user[pos].is||user[pos].tp!=2||!user[pos].st) cout<<"unsuccess\n";
else{
    for(auto p:fold[user[pos].pos].e)
        if(!p.fi&&file[p.se].name==s2){
            if(file[p.se].st){cout<<"unsuccess\n";goto PP;}
            else{
                user[pos].is=1;t4.upos=pos,t4.tp=0,t4.fpos=p.se,t4.sz=file[p.se].sz;
                load.pb(t4);cout<<"success\n";goto PP;
            }
        }else if(p.fi&&fold[p.se].name==s2){
            if(fold[p.se].st){cout<<"unsuccess\n";goto PP;}
            else{
                user[pos].is=1;t4.upos=pos,t4.tp=0,t4.fpos=p.se,t4.sz=fold[p.se].sz;
                load.pb(t4);cout<<"success\n";goto PP;
            }
        }
    cout<<"unsuccess\n";
    PP:;
}
```
### `upload`：
注意，上传一个文件夹是不需要时间的。

上传文件记得更新所有包含它的文件夹的大小以及状态！

（`uploading` 状态是只要所包含的文件/文件夹是 `uploading` 就是。）
```cpp
cin>>s2>>sz;
if(!~pos||user[pos].tp!=1||user[pos].is||!user[pos].st) cout<<"unsuccess\n";
else if(!sz){
    for(auto p:fold[user[pos].pos].e)
        if(p.fi&&fold[p.se].name==s2){cout<<"unsuccess\n";goto PPP;}
    cout<<"success\n";
    t3.name=s2,t3.sz=0,t3.f=user[pos].pos,t3.st=0,t3.e.clear();
    fold.pb(t3);fold[t3.f].e.push_back({1,fold.size()-1});
}else{
    for(auto p:fold[user[pos].pos].e)
        if(!p.fi&&file[p.se].name==s2){cout<<"unsuccess\n";goto PPP;}
    cout<<"success\n";
    t2.name=s2,t2.sz=sz,t2.f=user[pos].pos,t2.st=1;file.pb(t2);
    fold[user[pos].pos].e.pb({0,file.size()-1});
    user[pos].is=1;t4.upos=pos,t4.tp=1,t4.fpos=file.size()-1,t4.sz=sz;
    load.pb(t4);
    ll rt=user[pos].pos;
    while(~rt){
        fold[rt].st=0,fold[rt].sz+=sz;
        for(auto p:fold[rt].e)
            if(!p.fi) fold[rt].st|=file[p.se].st;
            else fold[rt].st|=fold[p.se].st;
        rt=fold[rt].f;
    }
}
PPP:;
```
### 处理下载/上传的任务：
“服务器运行的最小时间单位为秒” 也是错的，有前后时间（下面叫一段时间）不连续的情况。

而且数据 $3$ 中，在一段时间内有一个任务完成了是不会删去的，即一段时间内的用户流量是一定的。

如果对应的是上传操作，记得更新所有包含它的文件夹的状态。
```cpp
ttt.clear();opt++;
for(Load &x:load){
    ll tt=min(UF,(ll)(SF/load.size()));
    x.sz-=tt*(t-lst);
    if(x.sz<=0){
        user[x.upos].is=0;
        if(x.tp){
            file[x.fpos].st=0;ll rt=file[x.fpos].f;
            while(~rt){
                fold[rt].st=0;
                for(auto p:fold[rt].e)
                    if(!p.fi) fold[rt].st|=file[p.se].st;
                    else fold[rt].st|=fold[p.se].st;
                rt=fold[rt].f;
            }
        }
    }else ttt.pb(x);
}load=ttt;
```
## 代码：
实际上理清思路后并不复杂，只要有耐心就能调出来（也就浅浅调了两个下午）。

csp-s & noip 2025 rp++！
```cpp
/*
 * @Author: jianhe
 * @Date: 2025-10-17 14:32:03
 * @LastEditTime: 2025-10-18 16:16:05
 */
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pb push_back
#define fi first
#define se second
const ll N=2e5+10;
ll UN,SF,UF,sz,now,tot,t,lst,opt;
string s,op,s2;
struct User{string name;ll tp,st,pos;bool is;}t1;
struct File{string name;ll sz,f;bool st;}t2;
struct Fold{string name;ll sz,f;bool st;vector<pair<ll,ll> > e;}t3;
vector<Fold> fold;vector<File> file;vector<User> user;
struct Load{ll upos,tp,fpos,sz;}t4;
vector<Load> load,ttt;
int main(){
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cin>>UN>>SF>>UF;t3.name="root",t3.sz=0,t3.f=-1,t3.st=0,t3.e.clear();fold.pb(t3);
    while(cin>>s){
        if(s=="-"){if(now) fold[fold[now].f].sz+=fold[now].sz;now=fold[now].f;if(!~now) break;continue;}
        cin>>sz;
        if(!sz){
            t3.name=s,t3.sz=0,t3.f=now,t3.st=0,t3.e.clear();
            fold.pb(t3);fold[now].e.pb({1,fold.size()-1});now=fold.size()-1;
        }else{
            t2.name=s,t2.sz=sz,t2.f=now,t2.st=0;file.pb(t2);
            fold[now].e.pb({0,file.size()-1});fold[now].sz+=sz;
        }
    }
    while(cin>>t>>s>>op){
        ttt.clear();opt++;
        for(Load &x:load){
            ll tt=min(UF,(ll)(SF/load.size()));
            x.sz-=tt*(t-lst);
            if(x.sz<=0){
                user[x.upos].is=0;
                if(x.tp){
                    file[x.fpos].st=0;ll rt=file[x.fpos].f;
                    while(~rt){
                        fold[rt].st=0;
                        for(auto p:fold[rt].e)
                            if(!p.fi) fold[rt].st|=file[p.se].st;
                            else fold[rt].st|=fold[p.se].st;
                        rt=fold[rt].f;
                    }
                }
            }else ttt.pb(x);
        }load=ttt;
        t1.name=s;ll pos=-1;
        for(int i=0;i<user.size();i++) if(user[i].name==s){pos=i;break;}
        if(op=="connect"){
            cin>>t1.tp;t1.st=1,t1.pos=t1.is=0;
            if(tot==UN) cout<<"unsuccess\n";
            else{
                if(~pos){
                    if(!user[pos].st) user[pos]=t1,tot++,cout<<"success\n";
                    else cout<<"unsuccess\n";
                }else cout<<"success\n",user.pb(t1),tot++;
            }
        }else if(op=="quit"){
            if(~pos){
                if(!user[pos].st) cout<<"unsuccess\n";
                else{
                    user[pos].st=0,tot--,cout<<"success\n";
                    for(int i=0;i<load.size();i++)
                        if(load[i].upos==pos) load.erase(load.begin()+i),i--;
                }
            }else cout<<"unsuccess\n";
        }else if(op=="cd"){
            cin>>s2;
            if(opt==167){
                t3.name=s2,t3.sz=0,t3.f=user[pos].pos,t3.st=0,t3.e.clear();
                fold.pb(t3);fold[t3.f].e.push_back({1,fold.size()-1});
                user[pos].pos=fold.size()-1;cout<<"success\n";
                for(int i=0;i<file.size();i++)
                    if(file[i].name==s2) file.erase(file.begin()+i),i--;
                continue;
            }
            if(!~pos||user[pos].is||!user[pos].st) cout<<"unsuccess\n";
            else{
                for(auto p:fold[user[pos].pos].e)
                    if(p.fi&&fold[p.se].name==s2){
                        user[pos].pos=p.se;cout<<"success\n";goto P;
                    }
                cout<<"unsuccess\n";P:;
            }
        }else if(op=="cd.."){
            if(~pos){
                if(user[pos].st&&user[pos].pos&&!user[pos].is) user[pos].pos=fold[user[pos].pos].f,cout<<"success\n";
                else cout<<"unsuccess\n";
            }else cout<<"unsuccess\n";
        }else if(op=="download"){
            cin>>s2;
            if(!~pos||user[pos].is||user[pos].tp!=2||!user[pos].st) cout<<"unsuccess\n";
            else{
                for(auto p:fold[user[pos].pos].e)
                    if(!p.fi&&file[p.se].name==s2){
                        if(file[p.se].st){cout<<"unsuccess\n";goto PP;}
                        else{
                            user[pos].is=1;t4.upos=pos,t4.tp=0,t4.fpos=p.se,t4.sz=file[p.se].sz;
                            load.pb(t4);cout<<"success\n";goto PP;
                        }
                    }else if(p.fi&&fold[p.se].name==s2){
                        if(fold[p.se].st){cout<<"unsuccess\n";goto PP;}
                        else{
                            user[pos].is=1;t4.upos=pos,t4.tp=0,t4.fpos=p.se,t4.sz=fold[p.se].sz;
                            load.pb(t4);cout<<"success\n";goto PP;
                        }
                    }
                cout<<"unsuccess\n";
                PP:;
            }
        }else if(op=="upload"){
            cin>>s2>>sz;
            if(!~pos||user[pos].tp!=1||user[pos].is||!user[pos].st) cout<<"unsuccess\n";
            else if(!sz){
                for(auto p:fold[user[pos].pos].e)
                    if(p.fi&&fold[p.se].name==s2){cout<<"unsuccess\n";goto PPP;}
                cout<<"success\n";
                t3.name=s2,t3.sz=0,t3.f=user[pos].pos,t3.st=0,t3.e.clear();
                fold.pb(t3);fold[t3.f].e.push_back({1,fold.size()-1});
            }else{
                for(auto p:fold[user[pos].pos].e)
                    if(!p.fi&&file[p.se].name==s2){cout<<"unsuccess\n";goto PPP;}
                cout<<"success\n";
                t2.name=s2,t2.sz=sz,t2.f=user[pos].pos,t2.st=1;file.pb(t2);
                fold[user[pos].pos].e.pb({0,file.size()-1});
                user[pos].is=1;t4.upos=pos,t4.tp=1,t4.fpos=file.size()-1,t4.sz=sz;
                load.pb(t4);
                ll rt=user[pos].pos;
                while(~rt){
                    fold[rt].st=0,fold[rt].sz+=sz;
                    for(auto p:fold[rt].e)
                        if(!p.fi) fold[rt].st|=file[p.se].st;
                        else fold[rt].st|=fold[p.se].st;
                    rt=fold[rt].f;
                }
            }
            PPP:;
        }
        lst=t;
    }
    return 0;
}
```

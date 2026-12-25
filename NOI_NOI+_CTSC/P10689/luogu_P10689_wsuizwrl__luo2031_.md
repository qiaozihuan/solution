[传送门](https://www.luogu.com.cn/problem/P10689)
## 大意
写一个数据结构，支持以下操作：  
1. 区间加。
2. 区间翻转。
3. 区间旋转。
4. 插入。
5. 删除。
6. 查询区间最小值。
## 思路
FHQ Treap 解析。  
**Treap（树堆）=Tree+Heap，是一种平衡树，每个节点有随机的优先级 priority**  
**FHQ Treap= 无旋（分裂合并） Treap**  
### 分裂
按排名分裂。若当前节点左子树大小加一不小于排名，则它与左子树都在左树，继续分裂右子树：  
![](https://cdn.luogu.com.cn/upload/image_hosting/1lwtdzor.png)  
分裂结束后，将右子树的左树作为它的右子树。  
否则，它与右子树都在右树，继续分裂左子树：  
![](https://cdn.luogu.com.cn/upload/image_hosting/92yrixqt.png)  
记得更新当前节点信息。
```cpp line-numbers lines=6-9,11-14
pair<int,int>split_by_rank(int rot,int rk){
    if(!rot)return {0,0};
    push_down(rot);
    pair<int,int>res;
    if(sz(ls(nds[rot]))+1<=rk){
        res.first=rot;
        pair<int,int>sn=split_by_rank(nds[rot].rs,rk-sz(ls(nds[rot]))-1);
        nds[rot].rs=sn.first;
        res.second=sn.second;
    }else{
        res.second=rot;
        pair<int,int>sn=split_by_rank(nds[rot].ls,rk);
        nds[rot].ls=sn.second;
        res.first=sn.first;
    }
    push_up(rot);
    return res;
}
```
### 合并
比较两点的优先级，大者在上。若第一个在上面，合并它的右子树和第二个：  
![](https://cdn.luogu.com.cn/upload/image_hosting/kw3k23tt.png)  
否则，合并第二个的左子树和第一个：  
![](https://cdn.luogu.com.cn/upload/image_hosting/d7cc1i0m.png)  
```cpp line-numbers
int merge(int x,int y){//返回新的根
    if(!(x&&y))return x+y;
    if(nds[x].pr>nds[y].pr){push_down(x);//只下传新的根
        nds[x].rs=merge(nds[x].rs,y);
        push_up(x);
        return x;
    }else{push_down(y);//只下传新的根
        nds[y].ls=merge(x,nds[y].ls);
        push_up(y);
        return y;
    }
}
```
### 区间加
维护一个加法标记。记得下传。  
```cpp line-numbers
if(add(nds[pos])){
    vl(nds[pos])+=add(nds[pos]);
    nds[pos].mn+=add(nds[pos]);
    if(nds[pos].ls)
        add(ls(nds[pos]))+=add(nds[pos]);
    if(nds[pos].rs)
        add(rs(nds[pos]))+=add(nds[pos]);
    add(nds[pos])=0;
}
---------------------------------------------------
bool add_val_on_range(int range_l,int range_r,int add_val){
    auto[x,y]=split_by_rank(rt,range_r);
    auto[z,w]=split_by_rank(x,range_l-1);
    add(nds[w])+=add_val;
    rt=merge(merge(z,w),y);
    return 1;
}
```
### 区间翻
维护一个翻转标记。   
```cpp line-numbers
if(rev(nds[pos])){
    swap(nds[pos].ls,nds[pos].rs);
    rev(ls(nds[pos]))^=1;
    rev(rs(nds[pos]))^=1;
    rev(nds[pos])=0;
}
---------------------------------------------------
bool reverse_range(int range_l,int range_r){
    auto[x,y]=split_by_rank(rt,range_r);
    auto[z,w]=split_by_rank(x,range_l-1);
    rev(nds[w])^=1;
    rt=merge(merge(z,w),y);
    return 1;
}
```
### 区间旋
显然旋转 $r-l+1$ 此无意义，所以 $p\gets p\bmod (r-l+1)$。然后，将旋转过的（末尾 $p$ 个数）换到区间前端。  
```cpp line-numbers
bool revolve_range(int range_l,int range_r,int vol_p){
    vol_p%=range_r-range_l+1;
    auto[x,y]=split_by_rank(rt,range_r);
    auto[a,b]=split_by_rank(x,range_r-vol_p);
    auto[z,w]=split_by_rank(a,range_l-1);
    rt=merge(z,merge(merge(b,w),y));
    return 1;
}
```
### 插入
按插入位置分裂，新建节点后合并回来。  
```cpp line-numbers
bool insert_num(int after_pos,int val){
    auto[x,y]=split_by_rank(rt,after_pos);
    si++;
    nds[si].vl=val;nds[si].ky=si;nds[si].mn=val;
    rt=merge(x,merge(si,y));
    return 1;
}
```
### 删除
按删除位置分裂为三部分，中间的丢掉，两边的合并。  
```cpp line-numbers
bool delete_num(int del_pos){
    auto[x,y]=split_by_rank(rt,del_pos-1);
    auto[z,w]=split_by_rank(y,1);
    rt=merge(x,w);
    return 1;
}
```
### 查询
分裂出来后直接查询标记。记得开 `long long`。
```cpp line-numbers
long long ask_min_range(int range_l,int range_r){
    auto[x,y]=split_by_rank(rt,range_r);
    auto[z,w]=split_by_rank(x,range_l-1);
    long long res=nds[w].mn;
    rt=merge(merge(z,w),y);
    return res;
}
```
做完了。
## Code
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
class super_FHQ_Treap{
	struct node{//结构体
		int ky;
		long long vl;
		int sz;
		int pr;
		int ls;
		int rs;
		bool rev;
		long long add;
		long long mn;
		node():ky(0),vl(0),sz(1),pr(rand()*rand()),ls(0),rs(0),rev(0),add(0),mn(0){}
	}nds[200001];
	int rt=0,si=0;
    //猎奇函数
	node& ls(node& p){return nds[p.ls];}
	node& rs(node& p){return nds[p.rs];}
	int key(node& p){return p.ky;}
	int& sz(node& p){return p.sz;}
	bool& rev(node& p){return p.rev;}
	long long& add(node& p){return p.add;}
	long long& vl(node& p){return p.vl;}
	void push_down(int pos){//下传
		if(!pos)return ;
		if(add(nds[pos])){
			vl(nds[pos])+=add(nds[pos]);
			nds[pos].mn+=add(nds[pos]);
			if(nds[pos].ls)
				add(ls(nds[pos]))+=add(nds[pos]),\
				ls(nds[pos]).mn+=add(nds[pos]);
			if(nds[pos].rs)
				add(rs(nds[pos]))+=add(nds[pos]),\
				rs(nds[pos]).mn+=add(nds[pos]);
			add(nds[pos])=0;
		}if(rev(nds[pos])){
			swap(nds[pos].ls,nds[pos].rs);
			rev(ls(nds[pos]))^=1;
			rev(rs(nds[pos]))^=1;
			rev(nds[pos])=0;
		}
	}
	void push_up(int pos){//合并信息
		push_down(pos);
		sz(nds[pos])=1+sz(ls(nds[pos]))+sz(rs(nds[pos]));
		long long Rs=LLONG_MAX;
		if(nds[pos].ls)Rs=min(Rs,ls(nds[pos]).mn);
		if(nds[pos].rs)Rs=min(Rs,rs(nds[pos]).mn);
		nds[pos].mn=min(nds[pos].vl,Rs);
	}
	pair<int,int>split_by_rank(int rot,int rk){//分裂
		if(!rot)return {0,0};
		push_down(rot);
		pair<int,int>res;
		if(sz(ls(nds[rot]))+1<=rk){
			res.first=rot;
			pair<int,int>sn=split_by_rank(nds[rot].rs,rk-sz(ls(nds[rot]))-1);
			nds[rot].rs=sn.first;
			res.second=sn.second;
		}else{
			res.second=rot;
			pair<int,int>sn=split_by_rank(nds[rot].ls,rk);
			nds[rot].ls=sn.second;
			res.first=sn.first;
		}
		push_up(rot);
		return res;
	}
	int merge(int x,int y){//合并
		if(!(x&&y))return x+y;
		if(nds[x].pr>nds[y].pr){
            push_down(x);
			nds[x].rs=merge(nds[x].rs,y);
			push_up(x);
			return x;
		}else{
            push_down(y);
			nds[y].ls=merge(x,nds[y].ls);
			push_up(y);
			return y;
		}
	}
public:
	super_FHQ_Treap(){nds[0].sz=0;}//初始化
	bool add_val_on_range(int range_l,int range_r,int add_val){//#1
		auto[x,y]=split_by_rank(rt,range_r);
		auto[z,w]=split_by_rank(x,range_l-1);
		add(nds[w])+=add_val;
		rt=merge(merge(z,w),y);
		return 1;
	}
	bool reverse_range(int range_l,int range_r){//#2
		auto[x,y]=split_by_rank(rt,range_r);
		auto[z,w]=split_by_rank(x,range_l-1);
		rev(nds[w])^=1;
		rt=merge(merge(z,w),y);
		return 1;
	}
	bool revolve_range(int range_l,int range_r,int vol_p){//#3
		vol_p%=range_r-range_l+1;
		auto[x,y]=split_by_rank(rt,range_r);
		auto[a,b]=split_by_rank(x,range_r-vol_p);
		auto[z,w]=split_by_rank(a,range_l-1);
		rt=merge(z,merge(merge(b,w),y));
		return 1;
	}
	bool insert_num(int after_pos,int val){//#4
		auto[x,y]=split_by_rank(rt,after_pos);
		si++;
		nds[si].vl=val;nds[si].ky=si;nds[si].mn=val;
		rt=merge(x,merge(si,y));
		return 1;
	}
	bool push_back(int val){//构造
		si++;
		nds[si].vl=val;nds[si].ky=si;nds[si].mn=val;
		rt=merge(rt,si);
		return 1;
	}
	bool delete_num(int del_pos){//#5
		auto[x,y]=split_by_rank(rt,del_pos-1);
		auto[z,w]=split_by_rank(y,1);
		rt=merge(x,w);
		return 1;
	}
	long long ask_min_range(int range_l,int range_r){//#6
		auto[x,y]=split_by_rank(rt,range_r);
		auto[z,w]=split_by_rank(x,range_l-1);
		long long res=nds[w].mn;
		rt=merge(merge(z,w),y);
		return res;
	}
}treap;
int n,m,a;
string coma;
int x,y,d;
signed main(){
	srand(time(0)*114514);//加大随机度
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a;
		treap.push_back(a);
	}
	cin>>m;
	while(m--){
		cin>>coma>>x;
		if(coma=="ADD"){
			cin>>y>>d;
			treap.add_val_on_range(x,y,d);
		}if(coma=="REVERSE"){
			cin>>y;
			treap.reverse_range(x,y);
		}if(coma=="REVOLVE"){
			cin>>y>>d;
			treap.revolve_range(x,y,d);
		}if(coma=="INSERT"){
			cin>>y;n++;
			treap.insert_num(x,y);
		}if(coma=="DELETE"){
			n--;
			treap.delete_num(x);
		}if(coma=="MIN"){
			cin>>y;
			cout<<treap.ask_min_range(x,y)<<endl;
		}
	}
    return 0;///完结撒花
}
```

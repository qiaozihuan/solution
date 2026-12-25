题意已经够简洁了不再赘述。

众所~不~周知，可持久化线段树就是主席树，是一种支持访问或修改一个序列某一历史版本的数据结构。

首先，让我们看一张图来认识主席树。
![pVMPqgK.png](https://s21.ax1x.com/2025/07/06/pVMPqgK.png)
这张比较抽象的主席树的图来可以比较形象的反映出主席树的性质：
1. 主席树有很多根，且每个根都可以构成一棵完整的线段树；
2. 每个节点不止一个父节点；
3. 每次修改会增加树的高度个节点；
4. 增加的非叶子结点连接一个修改后的子节点和一个被修改版本的对应的未被修改的节点（这句话有点抽象慢慢理解）。

知道了主席树的性质，那么就知道了主席树的实现原理。首先我们不能用常规的方式存储线段树，要用动态开点。

需要以下几个变量：
```cpp
const int N=1e6+5;
const int MAXN=4e7+5;
int a[N];//原序列
int val[MAXN],ls[MAXN],rs[MAXN],cnt;//分别表示：值，左儿子，右儿子，节点编号
int Rt[N],vcnt;//Rt[i]表示i版本下线段树的根，vcnt表示最新版本的编号
```

然后先把最初版本存储下来，也就是建树，时间复杂度 $\mathcal O(n)$。
```cpp
inline void build(int &x,int l,int r){
	x=++cnt;
	if(l==r){
		val[x]=a[l];
		return;
	}
	int mid=l+r>>1;
	build(ls[x],l,mid);
	build(rs[x],mid+1,r);
	return;
}
```

然后更新版本，修改节点数量为树的高度，即 $\log n$ 个节点，时间复杂度 $\mathcal O(\log n)$。
```cpp
inline void update(int &x,int lx,int nowl,int nowr,int pos,int k){
//x为修改后版本的对应节点编号，lx为被修改版本的对应节点编号，nowl，nowr为当前节点维护的左右端点，pos为修改的编号，k为修改的值
	x=++cnt;
	val[x]=val[lx];//复制节点
	ls[x]=ls[lx];
	rs[x]=rs[lx];
	if(nowl==nowr){
		val[x]=k;//更新
		return;
	}
	int mid=nowl+nowr>>1;
	if(pos<=mid)update(ls[x],ls[lx],nowl,mid,pos,k);
	if(mid<pos)update(rs[x],rs[lx],mid+1,nowr,pos,k);
	return; 
}
```

查询答案，时间复杂度 $\mathcal O(\log n)$。
```cpp
inline int query(int &x,int lx,int nowl,int nowr,int pos){//变量名含义同update
	if(!x)x=++cnt;
	val[x]=val[lx];//在本题中，两种操作都会产生一个新版本，所以要同update操作
	ls[x]=ls[lx];
	rs[x]=rs[lx];
	if(nowl==nowr)return val[x];
	int mid=nowl+nowr>>1;
	if(pos<=mid)return query(ls[x],ls[lx],nowl,mid,pos);
	if(mid<pos)return query(rs[x],rs[lx],mid+1,nowr,pos);
}
```
其实跟普通线段树的修改查询区别不大，最大不同就是修改查询要改变根，复制节点（改版本），其他基本相同。

大多数题目中空间限制都较为宽松，因此一般不用担心空间超限的问题，所以大胆开大空间。

完整代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=1e6+5;
const int MAXN=4e7+5;
int n,m;
int a[N];
int val[MAXN],ls[MAXN],rs[MAXN],cnt;
int Rt[N],vcnt;
inline void build(int &x,int l,int r){
	x=++cnt;
	if(l==r){
		val[x]=a[l];
		return;
	}
	int mid=l+r>>1;
	build(ls[x],l,mid);
	build(rs[x],mid+1,r);
	return;
}
inline void update(int &x,int lx,int nowl,int nowr,int pos,int k){
	x=++cnt;
	val[x]=val[lx];
	ls[x]=ls[lx];
	rs[x]=rs[lx];
	if(nowl==nowr){
		val[x]=k;
		return;
	}
	int mid=nowl+nowr>>1;
	if(pos<=mid)update(ls[x],ls[lx],nowl,mid,pos,k);
	if(mid<pos)update(rs[x],rs[lx],mid+1,nowr,pos,k);
	return; 
}
inline int query(int &x,int lx,int nowl,int nowr,int pos){
	if(!x)x=++cnt;
	val[x]=val[lx];
	ls[x]=ls[lx];
	rs[x]=rs[lx];
	if(nowl==nowr)return val[x];
	int mid=nowl+nowr>>1;
	if(pos<=mid)return query(ls[x],ls[lx],nowl,mid,pos);
	if(mid<pos)return query(rs[x],rs[lx],mid+1,nowr,pos);
}
signed main(){
	IOS;
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i];
	build(Rt[0],1,n);
	while(m--){
		int v,opt;
		cin>>v>>opt;
		if(opt==1){
			int p,c;
			cin>>p>>c;
			update(Rt[++vcnt],Rt[v],1,n,p,c);
		}
		else{
			int p;
			cin>>p;
			cout<<query(Rt[++vcnt],Rt[v],1,n,p)<<endl;
		}
	}
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/222665316)。

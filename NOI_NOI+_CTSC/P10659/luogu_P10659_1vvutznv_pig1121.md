由~~标签~~维护链信息想到 LCT。

操作 1/2/3/4 看起来都非常正常，所以正常维护。

关键在于操作 5：

第一眼看见操作 5 显然会想到直接 `access` 然后在 splay 树上打翻转标记。

接着你开心地测了样例，结果输出：
```
0 
0
6
0
19
```
为什么？因为 LCT 中 splay 树的节点不仅维护了权值，还维护了树的形态，如果直接翻转将会改变节点的深度。

然后你又想：下推标记时只换权值不就行了吗？

但是这样连翻转都无法完成，因为子树没有被交换。

不过你已经离正解不远了：

注意到如果交换儿子会影响深度，但只交换权值无法正常翻转。

尝试将树的形态和权值分开维护：

将两颗树的每一个 splay 一一对应，则一个点的权值就是它在对应的那一棵权值树里排名相同的点的权值。

对权值树维护标记，然后 `access` 时利用形态树找父亲即可。

具体地，对于位置树的每个**节点**维护一个 `pos[]` 数组，表示**当这个节点是 splay 的根节点**时，它所在的形态 splay 对应的权值 splay 中的**任意一个节点**，其目的是找到对应的权值 splay。

可以在 `rotate` 函数中像这样维护：
```cpp
void rotate(int p){
	int f=lct[p].fa,ff=lct[f].fa;
	int l=(lct[f].ch[1]==p),r=!l;
	if(!isroot(f))lct[ff].ch[(lct[ff].ch[1]==f)]=p;
	else pos[p]=pos[f];//只需要保证根节点的pos正确
	lct[p].fa=ff;
	lct[f].fa=p;
	lct[lct[p].ch[r]].fa=f;
	lct[f].ch[l]=lct[p].ch[r];
	lct[p].ch[r]=f;
	update(f);
	update(p);
}
```

而要找到一个节点在权值树中的对应点，就将它先 `splay` 到根，然后通过 `pos[]` 数组找到对应树，在找到同样深度的点，就是它的对应点，实现如下：
```cpp
void setpos(int p){
	splay(p);
	splay(pos[p]);
	pos[p]=find(pos[p],lct[lct[p].ch[0]].size+1);
	splay(pos[p]);
}
```

现在我们就能在 `access` 中同时操作两颗树了,由于权值树已经丢失了路径信息，只保留了实链信息，它本质上其实是一个森林，故权值树的虚边是无意义的，在往上跳到下一条链时只能通过形态树，然后再找到下一条链中节点在形态树上的父亲的对应点，再将其儿子设为当前点的对应点，将对应点的父亲设为父亲的对应点：
```cpp
void access(int p){
	setpos(p);
	int rs=lct[p].ch[1],rss=lct[pos[p]].ch[1];
	pos[rs]=rss;
	lct[rss].fa=0;
	lct[p].ch[1]=lct[pos[p]].ch[1]=0;
	update(p);
	update(pos[p]);
	while(lct[p].fa){
		setpos(p);
		int fp=lct[p].fa;
		if(!fp)break;
		setpos(fp);
		int sp=lct[fp].ch[1],sm=lct[pos[fp]].ch[1];
		pos[sp]=sm;
		lct[fp].ch[1]=p;
		lct[lct[pos[fp]].ch[1]].fa=0;
		lct[pos[fp]].ch[1]=pos[p];//接上儿子
		lct[pos[p]].fa=pos[fp];//重新认父亲
		update(fp);
		update(pos[fp]);
		p=lct[p].fa;
    }
}
```

另外，对于形态树**所有可能改变树形态**的操作，权值树都必须再做一次，比如 `makeroot` 中的反转深度，会改变树的形态，所以权值树也要打翻转标记：
```cpp
void makeroot(int p){
	access(p);
	setpos(p);
	pushr(p);
	pushr(pos[p]);
}
```

剩下的就是正常的 LCT 操作，注意 `split` 时要返回的是权值树即可。

~~不会有人和我一样因为 $ 0 $ 号点的 `min` 没有赋值成 INF 调三天吧~~。

完整代码：
```cpp
#include<iostream>
#include<string>
#define int long long
#define endl '\n'

using namespace std;

struct node{
	int fa,ch[2],sum,mn,mx,rev,add,key,size;
};

node lct[100005];
int q[100005],top;
int pos[100005];

void update(int p){
	int l=lct[p].ch[0],r=lct[p].ch[1];
	lct[p].size=lct[l].size+lct[r].size+1;
	lct[p].sum=lct[l].sum+lct[r].sum+lct[p].key;
	lct[p].mn=min(min(lct[l].mn,lct[r].mn),lct[p].key);
	lct[p].mx=max(max(lct[l].mx,lct[r].mx),lct[p].key);
}

void pushr(int p){
	if(!p)return;
	lct[p].rev^=1;
	swap(lct[p].ch[0],lct[p].ch[1]);
}

void pusha(int p,int k){
	if(!p)return;
	lct[p].add+=k;
	lct[p].sum+=lct[p].size*k;
	lct[p].mn+=k;
	lct[p].mx+=k;
	lct[p].key+=k;
}

void pushdown(int p){
	int l=lct[p].ch[0],r=lct[p].ch[1];
	if(lct[p].rev){
		pushr(l);
		pushr(r);
		lct[p].rev=0;
	}
	if(lct[p].add){
		pusha(l,lct[p].add);
		pusha(r,lct[p].add);
		lct[p].add=0;
	}
}

bool isroot(int p){
	return lct[lct[p].fa].ch[0]!=p&&lct[lct[p].fa].ch[1]!=p;
}

void rotate(int p){
	int f=lct[p].fa,ff=lct[f].fa;
	int l=(lct[f].ch[1]==p),r=!l;
	if(!isroot(f))lct[ff].ch[(lct[ff].ch[1]==f)]=p;
    else pos[p]=pos[f];
	lct[p].fa=ff;
	lct[f].fa=p;
	lct[lct[p].ch[r]].fa=f;
	lct[f].ch[l]=lct[p].ch[r];
	lct[p].ch[r]=f;
	update(f);
	update(p);
}

int find(int p,int k){
//	cout<<p<<' '<<k<<endl;;
	pushdown(p);
	int l=lct[p].ch[0],r=lct[p].ch[1];
	if(lct[l].size+1==k)return p;
	if(lct[l].size>=k)return find(l,k);
	return find(r,k-lct[l].size-1);
}

void splay(int p){
	top=1;
	q[top]=p;
	for(int i=p;!isroot(i);i=lct[i].fa)q[++top]=lct[i].fa;
	for(int i=top;i;i--)pushdown(q[i]);
	while(!isroot(p)){
		int f=lct[p].fa,ff=lct[f].fa;
		if(!isroot(f)){
			if((lct[f].ch[1]==p)^(lct[ff].ch[1]==f))rotate(p);
			else rotate(f);
		}
		rotate(p);
	}
}

void setpos(int p){
	splay(p);
	splay(pos[p]);
	pos[p]=find(pos[p],lct[lct[p].ch[0]].size+1);
	splay(pos[p]);
}

int flag[100005];
void print(int p,int k){
	if(isroot(p)&&k)return;
	pushdown(p);
	flag[p]=1;
	int l=lct[p].ch[0],r=lct[p].ch[1];
	if(l)print(l,1);
//	cout<<lct[p].key<<' ';
	if(r)print(r,1);
}

void access(int p){
	setpos(p);
	int rs=lct[p].ch[1],rss=lct[pos[p]].ch[1];
	pos[rs]=rss;
	lct[rss].fa=0;
	lct[p].ch[1]=lct[pos[p]].ch[1]=0;
	update(p);
	update(pos[p]);
	for(int i=0;lct[p].fa;p=lct[p].fa){
		setpos(p);
		int fp=lct[p].fa;
		if(!fp)break;
		setpos(fp);
		int sp=lct[fp].ch[1],sm=lct[pos[fp]].ch[1];
		pos[sp]=sm;
		lct[fp].ch[1]=p;
		lct[lct[pos[fp]].ch[1]].fa=0;
		lct[pos[fp]].ch[1]=pos[p];
		lct[pos[p]].fa=pos[fp];
		update(fp);
		update(pos[fp]);
//		lct[p].ch[1]=i;
//		update(p);
//		i=p;
	}
}

void makeroot(int p){
	access(p);
///	print(pos[p],0);
//	cout<<endl;
	setpos(p);
	pushr(p);
	pushr(pos[p]);
}

int split(int x,int y){
	makeroot(x);
	access(y);
	setpos(y);
	return pos[y];
}

void link(int x,int y){
	makeroot(x);
	setpos(y);
	lct[x].fa=y;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
    lct[0].mn=1e9;
	int n,m,r;
	cin>>n>>m>>r;
	for(int i=1;i<=n;i++)pos[i]=i+n,pos[i+n]=i;
	for(int i=1;i<=n*2;i++)lct[i].size=1;
	for(int i=1;i<n;i++){
		int x,y;
		cin>>x>>y;
		link(x,y);
	}
//	for(int i=1;i<=n;i++)cout<<lct[i].rev<<' ';
//	cout<<endl;
	while(m--){
		string opt;
		int x,y,k;
		cin>>opt>>x>>y;
		if(opt=="Increase"){
			cin>>k;
			pusha(split(x,y),k);
		}
		if(opt=="Sum")cout<<lct[split(x,y)].sum<<endl;
		if(opt=="Major")cout<<lct[split(x,y)].mx<<endl;
		if(opt=="Minor")cout<<lct[split(x,y)].mn<<endl;
		if(opt=="Invert")pushr(split(x,y));
//		print(pos[y],0);
//		cout<<endl;
//		for(int i=1;i<=n;i++)flag[i]=0;
//		for(int i=1;i<=n;i++){
//			if(flag[i]||!isroot(i))continue;
//			cout<<lct[i].rev<<endl;
//			print(i,0);
//			cout<<endl;
//			cout<<lct[pos[i]].rev<<endl;
//			print(pos[i],0);
//			cout<<endl;
//		}
	}
	return 0;
}
```

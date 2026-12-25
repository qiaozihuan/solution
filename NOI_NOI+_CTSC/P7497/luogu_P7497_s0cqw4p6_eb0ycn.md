传送门：[P7497](https://www.luogu.com.cn/problem/P7497)。

发个题解祭奠我做这道题逝去的四十个小时。

## 题意：

在线段树板子的基础上，增加一个封锁操作，每次封锁操作忽略 $x$ 回合以内的乘加操作。

## 思路（也是心路）

### 错解一

对于每次封锁操作，拆成两次操作（封锁和解封），封锁时直接给对应区间打上某个标记，解封的时候去掉。以后下传懒标记，如果发现当前区间被封锁就不下传。至于怎么增加“解封”操作，用链式前向星随便搞就行啦。

但是这个问题有很多，比如说当前区间没有被完全封锁，怎么下传懒标记？

### 错解二

（时间已经来到 13 号）

刚刚的做法样例都过不了。想想缺陷是什么：不能记录当前区间有几个数没被封锁。解决方法就是多维护三个值，表示区间未被封锁的数量，未被封锁的数的和，被封锁的数的和。

问题在于怎么下传懒标记。线段树板子下传懒标记是这样的：

```cpp
s[root<<1]=(1ll*s[root<<1]*l1[root]+1ll*(mid-l+1)*l2[root])%571373,s[root<<1|1]=(1ll*s[root<<1|1]*l1[root]+1ll*(r-mid)*l2[root])%571373;
l1[root<<1]=1ll*l1[root<<1]*l1[root]%571373,l1[root<<1|1]=1ll*l1[root<<1|1]*l1[root]%571373;
l2[root<<1]=(1ll*l2[root<<1]*l1[root]+l2[root])%571373,l2[root<<1|1]=(1ll*l2[root<<1|1]*l1[root]+l2[root])%571373;
l1[root]=1,l2[root]=0;
```

其中，加法标记的 $r-l+1$ 其实就是“未被封锁的数量”，只不过就是区间长度。同理，$s_{root}$ 表示的就是“未被封锁的数的和”。那我们类比一下，不难得出这道题的下传操作：

```cpp
if(l1[root]==1&&!l2[root])return;
if(!s3[root<<1])s1[root<<1]=(1ll*s1[root<<1]*l1[root]+1ll*len[root<<1]*l2[root])%1000000007,l1[root<<1]=1ll*l1[root]*l1[root<<1]%1000000007,l2[root<<1]=(1ll*l2[root<<1]*l1[root]+l2[root])%1000000007;
if(!s3[root<<1|1])s1[root<<1|1]=(1ll*s1[root<<1|1]*l1[root]+1ll*len[root<<1|1]*l2[root])%1000000007,l1[root<<1|1]=1ll*l1[root<<1|1]*l1[root]%1000000007,l2[root<<1|1]=(1ll*l2[root<<1|1]*l1[root]+l2[root])%1000000007;
l1[root]=1,l2[root]=0;
```

其中 $len$ 表示未被封锁的数量，$s_1$ 表示未被封锁的数的和，$s_2$ 表示被封锁的数的和，$s_3$ 就是是否整个区间被封锁。

然后你就……惊奇地发现样例二过不了。

### 正解

看看样例一有什么特点：只有一次封锁操作。

题目说了，同一区间的封锁操作时间不会更短，**但可能会被更长的覆盖**。

所以，存储封锁 buff 的数组不能单纯是 $0$ 或 $1$，而是储存当前区间叠了几个 buff。每次封锁操作把对应区间标记加一，解封的时候减一就行了。

行文至此，此题已解……吗？

肯定不是。这题有很多细节。

## 细节

1. 解封操作要 $k+x$ 时间结束以后才能进行，并且一次可能解封很多区间；

1. 对于加乘操作，如果当前区间全部被锁，直接跳过，否则要上传和下传；

1. 对于封锁操作，如果当前区间全部被覆盖在封锁区间里面，且这是第一次被锁，就要下传懒标记，不然如果子孙结点被封锁或解封，就乱套了（我在这卡了五个小时）；

1. 对于解封操作，如果当前区间被覆盖在“解放区”里面且完全解放了，并且不是叶子结点，一定要用儿子结点更新当前节点，因为儿子结点可能还没有解放；

1. 对于封锁和解封操作，如果当前区间没有全部覆盖在操作区间里面，就要递归。回溯上来以后，如果当前区间被完全封锁，就一定不能用儿子结点更新它（卡了我整整一晚上）。

现在这题算是做完了，但是敲代码也是很考验耐心的。加油，同志们！

## 代码

```cpp
#include<cstdio>
using namespace std;
int n,m,a[200001],s1[800000],s2[800000],s3[800000],len[800000],l1[800000],l2[800000],op,rl,rr,x,tot,head[200001],nxt[200001],vall[200001],valr[200001];
void build(int l,int r,int root){
	l1[root]=1,len[root]=r-l+1;
	if(l==r){s1[root]=a[l];return;}
	int mid=l+r>>1;
	build(l,mid,root<<1),build(mid+1,r,root<<1|1),s1[root]=(s1[root<<1]+s1[root<<1|1])%1000000007;
}
void pushdown(int l,int r,int root){
	if(l1[root]==1&&!l2[root])return;
	if(!s3[root<<1])s1[root<<1]=(1ll*s1[root<<1]*l1[root]+1ll*len[root<<1]*l2[root])%1000000007,l1[root<<1]=1ll*l1[root]*l1[root<<1]%1000000007,l2[root<<1]=(1ll*l2[root<<1]*l1[root]+l2[root])%1000000007;
	if(!s3[root<<1|1])s1[root<<1|1]=(1ll*s1[root<<1|1]*l1[root]+1ll*len[root<<1|1]*l2[root])%1000000007,l1[root<<1|1]=1ll*l1[root<<1|1]*l1[root]%1000000007,l2[root<<1|1]=(1ll*l2[root<<1|1]*l1[root]+l2[root])%1000000007;
	l1[root]=1,l2[root]=0;
}
void mul(int l,int r,int root){
	if(s3[root])return;
	if(rl<=l&&r<=rr){
		if(len[root])l1[root]=1ll*l1[root]*x%1000000007,l2[root]=1ll*l2[root]*x%1000000007,s1[root]=1ll*s1[root]*x%1000000007;
		return;
	}pushdown(l,r,root);
	int mid=l+r>>1;
	if(mid>=rl)mul(l,mid,root<<1);
	if(mid<rr)mul(mid+1,r,root<<1|1);
	s1[root]=(s1[root<<1]+s1[root<<1|1])%1000000007;
}
void add(int l,int r,int root){
	if(s3[root])return;
	if(rl<=l&&r<=rr){
		if(len[root])l2[root]=(l2[root]+x)%1000000007,s1[root]=(1ll*s1[root]+1ll*x*len[root])%1000000007;
		return;
	}pushdown(l,r,root);
	int mid=l+r>>1;
	if(mid>=rl)add(l,mid,root<<1);
	if(mid<rr)add(mid+1,r,root<<1|1);
	s1[root]=(s1[root<<1]+s1[root<<1|1])%1000000007;
}
void lo(int l,int r,int root){
	if(rl<=l&&r<=rr){
		if(r-l)pushdown(l,r,root);
		if(len[root])s2[root]=(s1[root]+s2[root])%1000000007,len[root]=s1[root]=0;
		++s3[root];
		return;
	}pushdown(l,r,root);
	int mid=l+r>>1;
	if(mid>=rl)lo(l,mid,root<<1);
	if(mid<rr)lo(mid+1,r,root<<1|1);
	if(!s3[root])len[root]=len[root<<1]+len[root<<1|1],s1[root]=(s1[root<<1]+s1[root<<1|1])%1000000007,s2[root]=(s2[root<<1]+s2[root<<1|1])%1000000007;
}
void unl(int l,int r,int root){
	if(rl<=l&&r<=rr){
		--s3[root];
		if(!s3[root]){
			if(l==r)s1[root]=s2[root],s2[root]=0,len[root]=1;
			else s1[root]=(s1[root<<1]+s1[root<<1|1])%1000000007,s2[root]=(s2[root<<1]+s2[root<<1|1])%1000000007,len[root]=len[root<<1]+len[root<<1|1];
		}
		return;
	}pushdown(l,r,root);
	int mid=l+r>>1;
	if(mid>=rl)unl(l,mid,root<<1);
	if(mid<rr)unl(mid+1,r,root<<1|1);
	if(!s3[root])len[root]=len[root<<1]+len[root<<1|1],s1[root]=(s1[root<<1]+s1[root<<1|1])%1000000007,s2[root]=(s2[root<<1]+s2[root<<1|1])%1000000007;
}
int query(int l,int r,int root){
	if(rl<=l&&r<=rr)return (s1[root]+s2[root])%1000000007;
	pushdown(l,r,root);
	int mid=l+r>>1,ret=0;
	if(mid>=rl)ret+=query(l,mid,root<<1);
	if(mid<rr)ret+=query(mid+1,r,root<<1|1);
	return ret%1000000007;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;++i)scanf("%d",a+i);build(1,n,1);
	for(int i=1;i<=m;++i){
		scanf("%d%d%d",&op,&rl,&rr);
		if(op==4)printf("%d\n",query(1,n,1));
		else{
			scanf("%d",&x);
			if(op==1)add(1,n,1);
			if(op==2)mul(1,n,1);
			if(op==3)lo(1,n,1),nxt[++tot]=head[i+x],head[i+x]=tot,vall[tot]=rl,valr[tot]=rr;
		}for(int j=head[i];j;j=nxt[j])rl=vall[j],rr=valr[j],unl(1,n,1);
	}return 0;}
```

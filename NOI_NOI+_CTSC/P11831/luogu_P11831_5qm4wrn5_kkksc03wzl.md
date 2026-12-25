考场上 2h 没想到 `bitset`，下了考场一看标签 20min 就会了，写加调试 1h。

然后 Day2 还没过掉 T1，这次省选就这么断送掉了。

觉得这道题只要不和我一样，提示这么明显还不去想 `bitset` 就不会切不掉了。

好的，下面说一下我的思路。

首先显然题目给的是个 DAG，但是 DAG 的连通性很难记录，我于是在考场上就认为这是极度不可做的。。

但是因为空间开到了两个 G，考虑用 `bitset` 存储记录能联通到的节点。

然后似乎还是不太可做，于是我开始考虑部分分。

如果不改变 $b$ 权值，我们显然可以考虑直接把它存到记录联通性的 `bitset` 里面，并且以 $a$ 权值为序开一个数据结构方便修改和查询，其中这个数据结构也是以 `bitset` 为基本类型的。

如果不改变 $a$ 权值，我们就考虑再把它存到记录联通性的 `bitset` 里面，并且以 $b$ 权值为序开一个数据结构，然后如果我们直接开树状数组的话就是在上面做二分，查找最大的 $b$，如果是分块的话就直接进行值域分块就好了。

然后正解其实就是把上面两个部分拼在一起，我们发现上面我们其实存到 `bitset` 里面的是某一个不变的权值，然而这道题目无论怎么变，图中点的原始编号一定不会发生改变，于是我们考虑分别对 $a,b$ 权值开一个分块（因为这样能平衡复杂度），然后大块上维护这个权值对应的原始编号的 `bitset`，局部只需要记录这个权值对应的原始编号即可。然后它的交换操作的更改可以直接做，就是 $O(1)$ 的，它的查询操作我们可以找 $a$ 权值在 $[l,r]$ 上的，具体就是把散块的直接丢到 `bitset` 里面，大块的或上去。然后把这个值与上查询的点所联通的 `bitset`，这就是我们需要的原始编号的范围，然后我们再到 $b$ 权值为序的分块上进行值域查询，先从大到小看看大块里面有没有以上找到的原始编号，有就直接在这个块里面从大到小枚举每个编号即可。

我们发现对于查询操作，无论是在 $a$ 序上的还是在 $b$ 序上的，散块操作整体复杂度为 $O(B)$，大块查询整体复杂度为 $O(\frac{n}{w})$，平衡一下发现理论上 $B$ 取 $\frac{n}{w^{\frac{1}{2}}}$时最优，实际上块长这样取就能过。整体复杂度 $O(\frac{n^2}{w^{\frac{1}{2}}})$，跑满了是 $1.25\times 10^9$ ，但是好像跑不太满，我在洛谷上最大的点 5.46s。然后这个场上几乎送分的黑题就切掉了。

## CODE

```cpp
#include<bits/stdc++.h>
#define N 100005
using namespace std;
inline int read(){
	int x=0;char ch=getchar();
	while(ch>'9'||ch<'0')ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return x;
}inline void write(int x){
	if(!x)return putchar('0'),void();
	char ch[20];ch[0]=0;
	while(x)ch[++ch[0]]=x%10^48,x/=10;
	while(ch[0])putchar(ch[ch[0]--]);
}vector<int>G[N];
int d[N],n,m,q,ra[N],rb[N],t,B,bel[N],st[N],ed[N],cnt,a[N],b[N];
bitset<N>S[N],Sa[2005],Sb[2005];
inline void topsort(){
	queue<int>q;
	for(int i=1; i<=n; i++)if(!d[i])q.push(i);
	while(!q.empty()){
		int x=q.front();q.pop();
		for(int i=0; i<G[x].size(); i++){
			int y=G[x][i];
			d[y]--;S[y]|=S[x];
			if(!d[y])q.push(y);
		}
	}
}bitset<N>T;
inline void update(int l,int r){
	bitset<N>s;s.reset();
	if(bel[l]==bel[r])for(int i=l; i<=r; i++)s[ra[i]]=1;
	else {
		for(int i=l; i<=ed[bel[l]]; i++)s[ra[i]]=1;
		for(int i=bel[l]+1; i<=bel[r]-1; i++)s|=Sa[i];
		for(int i=st[bel[r]]; i<=r; i++)s[ra[i]]=1;
	}
	T&=s;
}inline int find(){
	int id;
	for(id=cnt; id>=1; id--)if((T&Sb[id]).count()){break;}
	for(int i=ed[id]; i>=st[id]; i--)if(T[rb[i]]==1)return i;
	return 0;
}
int main(){
//	freopen("recall7.in","r",stdin);
//	freopen("recall.out","w",stdout);
	int c=read(),t=read();
	while(t--){
		n=read(),m=read(),q=read();
		B=max(1,n/8);
		cnt=n/B;
		if(n%B!=0)cnt++;
		for(int i=1; i<=n; i++){
			G[i].clear();d[i]=0;S[i].reset();S[i][i]=1;
		}
		while(m--){
			int x=read(),y=read();
			G[y].push_back(x),d[x]++;
		}
		for(int i=1; i<=n; i++)a[i]=read(),ra[a[i]]=i;
		for(int i=1; i<=n; i++)b[i]=read(),rb[b[i]]=i;
		
		for(int i=1; i<=cnt; i++){
			st[i]=ed[i-1]+1,ed[i]=min(n,st[i]+B-1);
			Sa[i]=0,Sb[i]=0;
			for(int j=st[i]; j<=ed[i]; j++){
				bel[j]=i;
				Sa[i][ra[j]]=1,Sb[i][rb[j]]=1;
			}
		}
		topsort();
		while(q--){
			int op=read(),x=read(),y=read(),z;
			if(op==1){
				Sa[bel[a[x]]][x]=0;Sa[bel[a[y]]][y]=0;
				swap(a[x],a[y]);ra[a[y]]=y,ra[a[x]]=x;
				Sa[bel[a[x]]][x]=1;Sa[bel[a[y]]][y]=1;
			}else if(op==2){
				Sb[bel[b[x]]][x]=0;Sb[bel[b[y]]][y]=0;
				swap(b[x],b[y]);rb[b[y]]=y,rb[b[x]]=x;
				Sb[bel[b[x]]][x]=1;Sb[bel[b[y]]][y]=1;
			}else{
				z=read();T=S[x];
				update(y,z);
				write(find());putchar('\n');
			}
		}
	}
	return 0;
} /*
0 1
6 7 1000
1 2
1 3
2 3
2 4
3 4
4 5
5 6
1 2 3 4 5 6 
4 3 2 1 6 5

*/
```


如果可以，我想回到前天，把这道题切掉，晚上复习一下 Matrix Tree，然后回到昨天，冷静地分析 T1，哪怕三个小时切掉也好，然后 T2 把边权为一的性质写掉（而不是眼睁睁地把性质看会却忘了怎么写），然后就可以圆我初中进队之梦了，但是过去只能追忆，时光不能重塑。


## AFO

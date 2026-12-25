可爱的珂朵莉题目的双倍经验。  

~~虽然我没犯过这个错误，但还是严肃强调：**可撤销并查集不能写路径压缩！**~~

# 思路
题意比较清晰了。  

有一个回溯操作，显然建出操作树。  
对于第 $i$ 个操作：如果是操作一或操作二，则 $i$ 与 $i-1$ 连边；否则 $i$ 与 $x$ 连边，$x$ 即为要回溯到的询问。  
我们对这棵树进行一遍 dfs 即可。

发现修改操作是连边，那么我们用可撤销并查集来维护。

对于每一个连通块，我们都维护一个序列分块，来做询问的第 $k$ 小编号。  

具体点就是每一个点我们都维护一个序列分块，设块长为 $B$。对于一个连通块的序列分块是 $find(\text{连通块中的数})$ 这个点上记录的序列分块。

对于每一个序列分块，只记录每一块的数的数量。做合并的时候，只需要合并 $find(x)$ 与 $find(y)$ 上序列分块的这个数组就行了。空间是 $O(\frac{n^2}{B})$。

做询问的时候，对于散块直接扫过去用并查集判断在不在这个连通块内。

做完了喵，平衡一下时间复杂度应该是 $O(n\sqrt{n\log n})$ 的。块长记得开大点。个人感觉不卡常且很好写。

# 代码
```cpp
/*
——我们的时间，就这样开始了。
海风吹拂着面颊……纯白色的羽毛从天空中降下。

我们手牵着手仰望着天空，立下要去恋爱的誓言————
*/
#include<bits/stdc++.h>
//#pragma GCC optimize(1,2,3,"Ofast","inline")
using namespace std;
inline int read(){
	int x=0;char ch=getchar();
	int f=1;
	for(;ch>'9'||ch<'0';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return x*f;
}
int n,q,h,t;
int a[500010],pos[500010],ans[500010],lll[500010];
struct Q{int x,y;}qs[500010];
char opt[500010];
int sum[500010][430];
int bls[500010],fa[500010];
int nnum[500010];
int st[500010][3],lens;
int head[500010],last[500010],nxt[500010];
inline int find(int k){
	if(fa[k]==k)return k;
	return find(fa[k]);
}
inline void merge(int x,int y){
	if(bls[x]<bls[y]){
		st[++lens][0]=x,st[lens][1]=y;
		st[lens][2]=0;
		fa[x]=y;
		nnum[y]+=nnum[x];
		for(int i=1;i<=t;i++)sum[y][i]+=sum[x][i];
	}
	else if(bls[x]>bls[y]){
		st[++lens][0]=y,st[lens][1]=x;
		st[lens][2]=0;
		fa[y]=x;
		nnum[x]+=nnum[y];
		for(int i=1;i<=t;i++)sum[x][i]+=sum[y][i];
	}
	else {
		st[++lens][0]=x,st[lens][1]=y;
		st[lens][2]=1;
		bls[y]++,fa[x]=y;
		nnum[y]+=nnum[x];
		for(int i=1;i<=t;i++)sum[y][i]+=sum[x][i];
	}
}

inline void cl(){
	int x=st[lens][0],y=st[lens][1];
	fa[x]=x,nnum[y]-=nnum[x];
	if(st[lens][2])bls[y]--;
	for(int i=1;i<=t;i++)sum[y][i]-=sum[x][i];
	lens--;
}

inline void dfs(int k){
	int x=qs[k].x,y=qs[k].y; 
	if(opt[k]==2){
		x=find(x),y=find(y);
		if(x!=y)merge(x,y);
	}
	if(opt[k]==1){
		x=find(x);
		if(nnum[x]<y)ans[k]=-1;
		else {
			int num=0;
			for(int i=1;i<=t;i++){
				if(num+sum[x][i]>=y){
					int L=(i-1)*h+1,R=min(i*h,n);
					for(int j=L;j<=R;j++){
						if(find(j)==x)num++;
						if(num==y){
							ans[k]=j;
							break;
						}
					}
					break;
				}
				num+=sum[x][i];
			}
		}
	}
	int z=head[k];
	while(z!=-1){
		dfs(z);
		z=nxt[z];
	}
	if(opt[k]==2&&x!=y)cl(); 
}
int main(){
	n=read(),q=read();
	int tql=read(); 
	h=1200,t=(n-1)/h+1;
	head[0]=-1;
	for(int i=1;i<=n;i++)a[i]=i,fa[i]=i,bls[i]=1,nnum[i]=1,lll[a[i]]=i;
	for(int i=1;i<=q;i++)head[i]=-1,nxt[i]=-1;
	for(int i=1;i<=n;i++){
		int bel=(a[i]-1)/h+1;
		sum[i][bel]++;
	}
	for(int i=1;i<=q;i++){
		opt[i]=read(),qs[i].x=read();
		if(opt[i]!=3)qs[i].y=read();
		if(opt[i]==3){
			if(head[qs[i].x]==-1)head[qs[i].x]=i,last[qs[i].x]=i;
			else nxt[last[qs[i].x]]=i,last[qs[i].x]=i;
		}
		else {
			if(head[i-1]==-1)head[i-1]=i,last[i-1]=i;
			else nxt[last[i-1]]=i,last[i-1]=i;
		}
	}
	dfs(0);
	for(int i=1;i<=q;i++)if(opt[i]==1)cout<<ans[i]<<'\n';
	return 0;
}

```

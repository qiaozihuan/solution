知识点：主席树、哈希、归并排序。

赛时哈希炸了被队友骂死了。

发现每个序列相比于上一个只有一个地方不一样，所以考虑主席树维护，每次就是在上一个版本上单点修改。

排序可以考虑归并排序，只需要稳定 $O(m\log m)$ 次比较。

那么如何比较两个序列的字典序大小呢？

主席树每个节点考虑维护哈希值，比较两个区间的时候可以在主席树上二分找到第一个不一样的位置，然后比较即可。

一次比较的复杂度是 $O(\log n)$，所以总复杂度是 $O(m\log n\log m)$ 的。

实现是容易的。

```cpp
//PA Mashup #2 赛时代码 
#include<bits/stdc++.h>
#define CKE if(CHECK)
#define FRE if(FIL)
#define MX 500005
#define int long long
using namespace std;
const int mod=2003880001,W=1000000009;//哈希的base和mod 
const int CHECK=0,FIL=0;int read();
int n,m,a[MX],P[MX],X[MX],qp[MX];
class ZxTree{
	public:
	int tree[MX*40],lazy[MX*40],son[MX*40][2];
	int root[MX]={1},cnt=1,srt[MX],by[MX];
	void create(int id){root[id]=++cnt;}
	//建树 
	void build(int t,int l,int r){
		if(l>=r){tree[t]=a[l];return;}
		int mid=(l+r)>>1;
		son[t][0]=++cnt;son[t][1]=++cnt;
		build(son[t][0],l,mid);
		build(son[t][1],mid+1,r);
		tree[t]=(tree[son[t][0]]*qp[r-mid]+tree[son[t][1]])%mod;
	}
	//单点修 
	void change(int rt,int t,int p,int l,int r,int w){
		if(l>=r){tree[t]=w;return;}
		int mid=(l+r)>>1;
		if(p<=mid){
			son[t][1]=son[rt][1],son[t][0]=++cnt;
			change(son[rt][0],son[t][0],p,l,mid,w);
		}else{
			son[t][0]=son[rt][0],son[t][1]=++cnt;
			change(son[rt][1],son[t][1],p,mid+1,r,w);
		}
		tree[t]=(tree[son[t][0]]*qp[r-mid]+tree[son[t][1]])%mod;
	}
	//比较两个序列大小关系 
	int comp(int t,int rt,int l,int r){
		if(tree[t]==tree[rt]) return t<rt; //如果一样比编号 
		if(l>=r) return tree[t]<tree[rt];
		int mid=(l+r)>>1;
		if(tree[son[t][0]]!=tree[son[rt][0]]) //如果左子树不一样，说明第一个不同的位置在左子树 
			return comp(son[t][0],son[rt][0],l,mid);
		else //反之，第一个不同的地方在右子树 
			return comp(son[t][1],son[rt][1],mid+1,r);
	}
	void Sort(int l,int r){//归并排序 
		if(l>=r) return;
		int mid=(l+r)>>1;
		Sort(l,mid);Sort(mid+1,r);//先排序完左右两侧 
		int Li=l,Ri=mid+1,o=l;
		for(int i=l;i<=r;i++) by[i]=srt[i];
		while(Li<=mid || Ri<=r){
			//双指针 
			if(Li>mid){srt[o++]=by[Ri++];}
			else if(Ri>r){srt[o++]=by[Li++];}
			else if(comp(root[by[Li]],root[by[Ri]],1,n)){srt[o++]=by[Li++];}
			else{srt[o++]=by[Ri++];}
		}
	}
}T;
signed main(){
	n=read();m=read();
	//这里序列的标号是0~m-1而不是1~m
	//因为奇怪的原因赛时给权值都+1了，实际应该不用 
	for(int i=1;i<=n;i++) a[i]=read()+1;
	qp[0]=1;
	for(int i=1;i<=n;i++) qp[i]=qp[i-1]*W%mod;
	T.build(1,1,n); 
	for(int i=1;i<m;i++){
		P[i]=read();X[i]=read()+1;T.create(i);
		T.change(T.root[i-1],T.root[i],P[i],1,n,X[i]);
		//用主席树维护，每次在上个版本单点修 
	}
 	for(int i=0;i<m;i++) T.srt[i]=i;
	T.Sort(0,m-1);
	for(int i=0;i<m;i++) printf("%lld ",T.srt[i]+1);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```

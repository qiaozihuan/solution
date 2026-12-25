颜色连续段的问题可以用线段树求解，因此本题也考虑使用线段树。若没有高度限制，线段树节点状态可以设为 $(sum,l,r)$，表示该区间内颜色连续段数量为 $sum$，左右端点颜色分别为 $l,r$。合并两个子区间是容易的。

但本题存在高度限制，因此需要扩展状态为 $(h,sum,l,r)$，表示当前的 $(sum,l,r)$ 在 $h_{now}\le h$ 时成立。每个节点用一个 vector 记录不同 $h$ 对应的状态，且 $h$ 递增。接下来考虑如何 pushup。

具体地，可以用双指针 $i,j$ 合并左右儿子。当右儿子已经处理完，或左儿子第 $i$ 个状态的高度小于右儿子第 $j$ 个状态的高度时，取左儿子的第 $i$ 个状态来生成父节点的一个状态。此时右子区间中高度不大于 $h_i$ 的最后一个状态就是第 $j-1$ 个，向父节点加入 $merge(lson_i,rson_{j-1})$ 即可。取右儿子生成时同理。

最后是修改操作。维护单点修改即可。但需要注意：对于区间 $[l,r]$，由于单点修改的下标递增，在修改到 $r$ 之前，该区间的信息都是不完整的，只有修改到 $r$ 时才执行 pushup。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9') f=(ch=='-')?-1:1,ch=getchar();
	while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=getchar();
	return x*f;
}
inline void print(int x){
	if(x<0) putchar('-'),x=-x;
	if(x>9) print(x/10);
	putchar(x%10+'0');
} 
const int N=1e6+10;
struct Sgt{
	struct st{int h,sum,l,r;};
	vector<st> tr[N<<2];
	st merge(st p,st q){
		if(!p.sum) return q;
		if(!q.sum) return p;
		st res;res.sum=p.sum+q.sum-(p.r==q.l);
		res.l=p.l,res.r=q.r,res.h=max(p.h,q.h);
		return res;
	}
	void psu(int k){
		for(int i=0,j=0;i<tr[k<<1].size()||j<tr[k<<1|1].size();){
			if(j==tr[k<<1|1].size()||(i<tr[k<<1].size()&&tr[k<<1][i].h<tr[k<<1|1][j].h)){
				if(j) tr[k].push_back(merge(tr[k<<1][i++],tr[k<<1|1][j-1]));
				else tr[k].push_back(tr[k<<1][i++]);
			}else{
				if(i) tr[k].push_back(merge(tr[k<<1][i-1],tr[k<<1|1][j++]));
				else tr[k].push_back(tr[k<<1|1][j++]);
			}
		}
	}
	void upd(int l,int r,int pos,int t,int h,int k){
		if(l==r){tr[k].push_back({h,1,t,t});return;}
		int mid=(l+r)>>1;
		if(pos<=mid) upd(l,mid,pos,t,h,k<<1);
		else upd(mid+1,r,pos,t,h,k<<1|1);
		if(r==pos) psu(k);
	}
	st qry(int l,int r,int x,int y,int h,int k){
		if(x<=l&&r<=y){
			if(tr[k][0].h>h) return {0,0,0,0};
			int L=0,R=tr[k].size()-1,mid,ans;
			while(L<=R){
				mid=(L+R)>>1;
				if(tr[k][mid].h<=h) ans=mid,L=mid+1;
				else R=mid-1;
			}return tr[k][ans];
		}
		int mid=(l+r)>>1;
		if(y<=mid) return qry(l,mid,x,y,h,k<<1);
		if(x>mid) return qry(mid+1,r,x,y,h,k<<1|1);
		return merge(qry(l,mid,x,y,h,k<<1),qry(mid+1,r,x,y,h,k<<1|1));
	}
}sgt;
int h[N],t[N];
signed main(){
	int n=read(),m=read(),k=read();
	for(int i=1;i<=n;i++) h[i]=read();
	for(int i=1;i<=n;i++) t[i]=read(),sgt.upd(1,n+m,i,t[i],h[i],1);
	int las=0,cnt=0;for(int _=1;_<=m;_++){
		int op=read();
		if(op==1){
			int l=read()^(k*las),r=read()^(k*las),x=read()^(k*las);
			print(las=sgt.qry(1,n+m,l,r,x,1).sum),putchar('\n');
		}else{
			int x=read()^(k*las),y=read()^(k*las);
			cnt++,sgt.upd(1,n+m,n+cnt,y,x,1);
		}
	}
	return 0;
}
```
::::

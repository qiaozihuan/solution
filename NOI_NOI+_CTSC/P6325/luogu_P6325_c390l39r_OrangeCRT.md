用值域线段树记录 $b$ 值在某个区间内的点 $a$ 的最大值。那么每次询问时，设询问 $a_i,b_i$，需要找到最左边的一个 $k$ 使得 $[b_i+1,k]$ 的最大值大于等于 $a_i$，可用二分解决。而 $b$ 值相同的点就在相同 $b$ 值开个 set 即可。

实现较为容易，时间复杂度 $O(n\log^2n)$：

```cpp
#include<cstdio>
#include<set>
#include<algorithm> 

#define int long long

int a,b,id,n,ua[200005],ub[200005],cnt,cnt2=1,cnt3;
char op;

bool zyh;
struct stutt{
	int id,aa;
	bool operator < (const stutt zz)const{
		return aa<zz.aa;
	}
};
struct kid{
	std::set<stutt>s;
}A[200005];
struct node{
	int lc,rc,t,jjj;
}sgt[4000005];
void add(int x,int v,int l=1,int r=2e9,int o=1){
	sgt[o].t=std::max(sgt[o].t,v);
	if(l==r){
		if(!sgt[o].jjj)sgt[o].jjj=++cnt3;
		A[sgt[o].jjj].s.insert({cnt+1,v});
		return;
	}
	int mid=(l+r)>>1;
	if(x<=mid){
		if(!sgt[o].lc)sgt[o].lc=++cnt2;
		add(x,v,l,mid,sgt[o].lc);
	}
	else{
		if(!sgt[o].rc)sgt[o].rc=++cnt2;
		add(x,v,mid+1,r,sgt[o].rc);
	}
}
int qu(int ll,int rr,int l=1,int r=2e9,int o=1){
	if(l>=ll&&r<=rr)return sgt[o].t;
	int mid=(l+r)>>1,ans=0;
	if(ll<=mid&&sgt[o].lc)ans=std::max(ans,qu(ll,rr,l,mid,sgt[o].lc));
	if(rr>mid&&sgt[o].rc)ans=std::max(ans,qu(ll,rr,mid+1,r,sgt[o].rc));
	return ans;
}
void qu2(int x,int v,int l=1,int r=2e9,int o=1){
	if(l==r){
		printf("%d\n",(*(A[sgt[o].jjj].s.lower_bound({-1,v}))).id);
		return;
	}
	int mid=(l+r)>>1;
	if(x<=mid)qu2(x,v,l,mid,sgt[o].lc);
	else qu2(x,v,mid+1,r,sgt[o].rc);
}
void fiw(int x,int v,int l=1,int r=2e9,int o=1){
	if(l==r){
		if(A[sgt[o].jjj].s.upper_bound({-1,v})!=A[sgt[o].jjj].s.end())printf("%d\n",(*(A[sgt[o].jjj].s.upper_bound({-1,v}))).id),zyh=1;
		return;
	}
	int mid=(l+r)>>1;
	if(x<=mid)fiw(x,v,l,mid,sgt[o].lc);
	else fiw(x,v,mid+1,r,sgt[o].rc);
}
signed main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%s",&op);
		if(op=='P'){
			scanf("%d",&id);
			zyh=0;
			fiw(ub[id],ua[id]);
			if(zyh)continue;
			int l=ub[id]+1,r=2e9,mid,ans=-2e9;
			while(l<=r){
				mid=(l+r)>>1;
				if(qu(ub[id]+1,mid)>=ua[id])ans=mid,r=mid-1;
				else l=mid+1;
			}
			if(ans==-2e9)puts("NE");
			else qu2(ans,ua[id]);
		}
		else{
			scanf("%d%d",&a,&b);
			add(b,a);cnt++;
			ua[cnt]=a,ub[cnt]=b;
		}
	}
}
```

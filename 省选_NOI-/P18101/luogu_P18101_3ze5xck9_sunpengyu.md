首先每一条颜色最后存不存在，只应当由后面的颜色来决定。如果完全覆盖，那么就不会显现。否则一定存在对应颜色。

考虑区间被覆盖的情况，分类讨论。首先对于操作 0，能被覆盖的情况就是，后面有操作 0 的右端点不小于他，或者一个较短的操作 0 和一个操作 1 联合起来灭掉了它。对于操作 1 来说也是类似的。所以我们使用 st 表可以求出一段区间内操作 0 的最大 $x$ 和操作 1 的最小 $x$。然后对于每一个操作去二分最远还能存在的位置记作 $nxt$，一直存在记作 $m+1$，二分的 check 的思路就是上面分类讨论中的情况。

然后问题就转化成了求区间 $[l,r]$ 内 $nxt_i \gt r$ 的下标数量。考虑离线操作按询问右端点从大到小排序，并使用树状数组来解决。

::::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=5e5+5,INF=2e9,M=25;
int n,m,q,op[N],x[N],nxt[N],ans[N],tr[N],pos[N],lg[N],mn[N][M],mx[N][M];
vector<int> vec;
struct node{
	int l,r,id;
	bool operator<(const node &a)const{
		return r>a.r;//按右端点从大到小排序
	};
}qry[N];
void init(){
	for(int i=2;i<N;i++) lg[i]=lg[i/2]+1;
	for(int i=1;i<=m;i++){
		if(op[i]==0) mx[i][0]=x[i],mn[i][0]=n+1;
		else mx[i][0]=0,mn[i][0]=x[i];
	}
	for(int j=1;j<=20;j++){
		for(int i=1;i+(1<<j)-1<=m;i++){
			mx[i][j]=max(mx[i][j-1],mx[i+(1<<(j-1))][j-1]);
			mn[i][j]=min(mn[i][j-1],mn[i+(1<<(j-1))][j-1]);
		}//求st表，定义上面讲过了
	}
}
int query_max(int l,int r){
	int k=lg[r-l+1];
	return max(mx[l][k],mx[r-(1<<k)+1][k]);
}
int query_min(int l,int r){
	int k=lg[r-l+1];
	return min(mn[l][k],mn[r-(1<<k)+1][k]);
}
bool check(int l,int r){
	int L=query_min(l+1,r),R=query_max(l+1,r);
	if(op[l]==0) return R>=x[l]||L<=R+1;
	else return L<=x[l]||L<=R+1;
}
int lowbit(int x){
	return x&(-x);
}
void add(int u,int val){
	while(u<=m){
		tr[u]+=val;
		u+=lowbit(u);
	}
}
int query(int u){
	int res=0;
	while(u){
		res+=tr[u];
		u-=lowbit(u);
	}
	return res;
}
bool cmp(int a,int b){
	return nxt[a]>nxt[b];
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++) cin>>op[i]>>x[i];
	for(int i=1;i<=q;i++){
		cin>>qry[i].l>>qry[i].r;
		qry[i].id=i;
	}
	sort(qry+1,qry+1+q);
	init();
	for(int i=1;i<=m;i++){
		int l=i+1,r=m,res=m+1;
		while(l<=r){
			int mid=l+r>>1;
			if(check(i,mid)) res=mid,r=mid-1;
			else l=mid+1;
		}
		nxt[i]=res;//二分求出nxt数组
	}
	for(int i=1;i<=m;i++) pos[i]=i;
	sort(pos+1,pos+1+m,cmp);
	int ptr=1;//使用类似双指针的方式解决
	for(int i=1;i<=q;i++){
		while(ptr<=m&&nxt[pos[ptr]]>qry[i].r){
			add(pos[ptr],1);
			ptr++;
		}//树状数组差分
		ans[qry[i].id]=query(qry[i].r)-query(qry[i].l-1);
	}
	for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
	return 0;
}
```

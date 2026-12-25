整体二分好题。

# 题意：

单点修改，二维区间查询。

# 思路：

像这种整体操作并且有明显单调性的题目，应该想到整体二分。

首先，可以发现，由于题目中不会让任何一寸土地的小麦增产，只会减产，所以如果一片土地不再盈利，那么它之后只会越来越差，我们可以用二分找到每片土地的最后盈利时刻。

至于如何判断一片土地是否符合要求，我们可以使用二维树状数组维护二维前缀和。

然后让我们快乐的整体二分即可。

:::success[AC code（十分有一百分不建议抄）]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+10,M=1e5+10;
int n,m,Q,T;
long long a[N][N],pre[N][N],bit[N][N];
struct Query{
	int l,r,L,R;
	long long b;
}qs[M];
struct stu{
	int x,y;
	long long z;
};
int ans[M];
vector<stu>stus[M];
struct Op{
	int x,y;
	long long z;
};
int lowbit(int x){
	return x&-x;
}
void add(int x,int y,long long tmp){
	for(int i=x;i<=n;i+=lowbit(i)){
		for(int j=y;j<=m;j+=lowbit(j)){
			bit[i][j]+=tmp;
		}
	}
}
long long sp(int x,int y){
	if(x<=0||y<=0)return 0;
	long long res=0;
	for(int i=x;i>0;i-=lowbit(i)){
		for(int j=y;j>0;j-=lowbit(j)){
			res+=bit[i][j];
		}
	}
	return res;
}
inline long long rr(int l,int r,int L,int R){
	return sp(L,R)-sp(l-1,R)-sp(L,r-1)+sp(l-1,r-1);
}
inline long long irs(int l,int r,int L,int R){
	return pre[L][R]-pre[l-1][R]-pre[L][r-1]+pre[l-1][r-1];
}
void solve(int L,int R,vector<int>&ids){
	if(ids.empty())return;
	if(L==R){
		if(L==0){
			for(int id:ids)ans[id]=0;
			return;
		}
		vector<Op>ops;
		for(const auto& e:stus[L]){
			add(e.x,e.y,e.z);
			ops.push_back({e.x,e.y,e.z});
		}
		for(int id:ids){
			const Query& q=qs[id];
			long long cur=irs(q.l,q.r,q.L,q.R)-rr(q.l,q.r,q.L,q.R);
			if(cur>=q.b)ans[id]=L;
			else ans[id]=L-1;
		}
		for(int i=(int)ops.size()-1;i>=0;--i){
			const Op& op=ops[i];
			add(op.x,op.y,-op.z);
		}
		return;
	}
	int mid=(L+R+1)>>1;
	vector<Op>ops;
	for(int i=max(L,1);i<=mid;++i){
		for(const auto&e:stus[i]){
			add(e.x,e.y,e.z);
			ops.push_back({e.x,e.y,e.z});
		}
	}
	vector<int>lll,rrr;
	for(int id:ids){
		const Query&q=qs[id];
		if(irs(q.l,q.r,q.L,q.R)-rr(q.l,q.r,q.L,q.R)>=q.b)rrr.push_back(id);
		else lll.push_back(id);
	}
	if(mid<R){
		solve(mid+1,R,rrr);
	}else{
		for(int id:rrr)ans[id]=R;
	}
	for(int i=(int)ops.size()-1;i>=0;--i){
		const Op&op=ops[i];
		add(op.x,op.y,-op.z);
	}
	solve(L,mid-1,lll);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>n>>m;
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			cin>>a[i][j];
		}
	}
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			pre[i][j]=pre[i-1][j]+pre[i][j-1]-pre[i-1][j-1]+a[i][j];
		}
	}
	cin>>Q;
	for(int i=1;i<=Q;++i){
		cin>>qs[i].l>>qs[i].r>>qs[i].L>>qs[i].R>>qs[i].b;
	}
	cin>>T;
	for(int i=1;i<=T;++i){
		int p;
		cin>>p;
		stus[i].resize(p);
		for(int k=0;k<p;++k){
			cin>>stus[i][k].x>>stus[i][k].y>>stus[i][k].z;
		}
	}
	vector<int>gg;
	for(int i=1;i<=Q;++i)gg.push_back(i);
	solve(0,T,gg);
	for(int i=1;i<=Q;++i){
		if(ans[i]==T)cout<<-1;
		else cout<<ans[i];
		if(i<Q)cout<<' ';
	}
	cout<<'\n';
	return 0;
}
```
:::

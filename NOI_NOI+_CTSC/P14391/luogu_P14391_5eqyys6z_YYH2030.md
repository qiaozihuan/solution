记忆化搜索好题。

我们定义 $f_{x,y,dir}$ 表示在 $x,y$ 这个点往 $dir$ 方向走的时候最远能走多远。

我们可以用记忆化搜索来计算这个东西。具体地，我们对于当前街道二分出在哪里转弯，如果没有就直接加上到底的贡献然后结束，否则就取转向左还是右的最大值。

复杂度的话由于一次查询一条街道最多算一次，因此复杂度 $\mathcal{O}(Q(H+W)\log(H+W))$。

:::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define endl '\n'
namespace yyh{
	int n,m,q;
	struct haha{
		static uint64_t get(uint64_t x) {
			x+= 0x9e3779b97f4a7c15;
			x=(x^(x>>30))*0xbf58476d1ce5e555;
			x=(x^(x>>27))*0x94d049bb133111ec;
			return x^(x>>31);
		}
		size_t operator()(uint64_t x)const{
			static const uint64_t FIXED_RANDOM=chrono::steady_clock::now().time_since_epoch().count();
			return get(x+FIXED_RANDOM);
		}
	};
	unordered_map<ll,ll,haha>ma;
	int a[50005],b[50005];
	int f1[50005][25],f2[50005][25],lg[50005];
	int get1(int l,int r){
		int k=lg[r-l+1];
		return max(f1[l][k],f1[r-(1<<k)+1][k]);
	}
	int get2(int l,int r){
		int k=lg[r-l+1];
		return max(f2[l][k],f2[r-(1<<k)+1][k]);
	}
	int find1(int x,int g){ 
		int t=m+1,l=x+1,r=m;
		while(l<=r){
			int mid=(l+r)>>1;
			if(get2(x+1,mid)>g)t=mid,r=mid-1;
			else l=mid+1;
		}
		return t;
	}
	int find2(int x,int g){
		int t=0,l=1,r=x-1;
		while(l<=r){
			int mid=(l+r)>>1;
			if(get2(mid,x-1)>g)t=mid,l=mid+1;
			else r=mid-1;
		}
		return t;
	}
	int find3(int x,int g){
		int t=0,l=1,r=x-1;
		while(l<=r){
			int mid=(l+r)>>1;
			if(get1(mid,x-1)>g)t=mid,l=mid+1;
			else r=mid-1;
		}
		return t;
	}
	int find4(int x,int g){
		int t=n+1,l=x+1,r=n;
		while(l<=r){
			int mid=(l+r)>>1;
			if(get1(x+1,mid)>g)t=mid,r=mid-1;
			else l=mid+1;
		}
		return t;
	}
	ll dfs(int x,int y,int d){
		ll op=((ll)x<<18)|((ll)y<<2)|d;
		if(ma.count(op))return ma[op];
		ll ans=0;
		if(d==1){
			int t=find1(y,a[x]);
			if(t==m+1)ans=m-y;
			else ans=t-y+max(dfs(x,t,0),dfs(x,t,3));
		}else if(d==2){
			int t=find2(y,a[x]);
			if(t==0)ans=y-1; 
			else ans=y-t+max(dfs(x,t,0),dfs(x,t,3)); 
		}else if(d==3){
			int t=find3(x,b[y]);
			if(t==0)ans=x-1;
			else ans=x-t+max(dfs(t,y,1),dfs(t,y,2));
		}else{
			int t=find4(x,b[y]); 
			if(t==n+1)ans=n-x;
			else ans=t-x+max(dfs(t,y,1),dfs(t,y,2)); 
		}
		return ma[op]=ans;
	}
	signed main(){
		cin>>n>>m>>q;
		for(int i=1;i<=n;i++)cin>>a[i],f1[i][0]=a[i];
		for(int i=1;i<=m;i++)cin>>b[i],f2[i][0]=b[i];
		int mm=max(n,m);
		for(int i=2;i<=mm;i++)lg[i]=lg[i>>1]+1;
		for(int i=1;i<=lg[n];i++)
			for(int j=1;j+(1<<i)-1<=n;j++)f1[j][i]=max(f1[j][i-1],f1[j+(1<<(i-1))][i-1]);
		for(int i=1;i<=lg[m];i++)
			for(int j=1;j+(1<<i)-1<=m;j++)f2[j][i]=max(f2[j][i-1],f2[j+(1<<(i-1))][i-1]);
		while(q--){
			int x,y;
			cin>>x>>y;
			ll ans=0;
			ans=max(ans,dfs(x,y,0));
			ans=max(ans,dfs(x,y,1));
			ans=max(ans,dfs(x,y,2));
			ans=max(ans,dfs(x,y,3));
			cout<<ans<<endl;
		}
		return 0;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	yyh::main();
	cerr<<"Time: "<<(double)clock()<<"ms";
	return 0;
}
```

:::

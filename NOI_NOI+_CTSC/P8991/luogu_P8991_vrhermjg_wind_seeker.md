~~来写篇时间排最后一名的题解。~~

### 做法

观察这道题目，**数据随机**和**第一个任务范围极其显眼**。实际上是在提示我们最后所取区间长度不会很长，没错，差不多只有 $2000$。

知道了这个点以后，我们可以直接分类做出前三个部分分。

然后考虑最后一个子任务分。考虑使用扫描线，每次扫到 $R$ 后，往前更新 $2000$ 的范围，每个点存的是到当前 $R$ 的最大答案。然后我们只需要分块查询即可。

### code
```cpp
/*********************************************************************
    作者: wind_seeker
    日期: 2023-07-08 08:07 
*********************************************************************/
#include<bits/stdc++.h>
#define int long long
#define pb push_back
#define mp make_pair
#define fi first
#define se second
using namespace std;
const int N=5e5+1e3;

int n,m,a[N],sum[N],sz,tot,block[N],L[N],R[N];
vector<pair<int,int> > q[N];
pair<int,int> answer,num[N],blsum[N],ans[N];

inline int read(){
	int res=0,f=1;char c=getchar();
	for(;!isdigit(c);c=getchar()) if(c=='-') f=-1;
	for(;isdigit(c);c=getchar()) res=(res<<3)+(res<<1)+(c^48);
	return res*f;
}

void ckmax(pair<int,int> &X,pair<int,int> Y){
	if(X.fi*Y.se<X.se*Y.fi) X=Y;	
}

pair<int,int> calc(int l,int r){
	auto X=mp(0ll,1ll);
	int lb=block[l],rb=block[r];
	if(lb==rb){
		for(int i=l;i<=r;i++) ckmax(X,num[i]);
		return X;
	}
	for(int i=l;i<=R[lb];i++) ckmax(X,num[i]);
	for(int i=L[rb];i<=r;i++) ckmax(X,num[i]);
	for(int i=lb+1;i<=rb-1;i++) ckmax(X,blsum[i]);
	return X;
}

void solve(int R){
	for(int i=R;i>=max(R-2000+1,1ll);i--){
		ckmax(num[i],mp((sum[R]-sum[i-1])*(sum[R]-sum[i-1]),R-i+1));
		ckmax(blsum[block[i]],num[i]);
	}
	for(auto v:q[R])
		ans[v.se]=calc(v.fi,R);
}

signed main(){
//	freopen("C.in","r",stdin);
//	freopen("C.out","w",stdout);
	n=read();
	for(int i=1;i<=n;i++) a[i]=read(),sum[i]=sum[i-1]+a[i],num[i].fi=0,num[i].se=1;
	m=read();
	for(int i=1,l,r;i<=m;i++){
		l=read(),r=read();
		q[r].pb(mp(l,i));
	}
	if(m==1){
		answer.fi=0,answer.se=1;
		for(int i=1;i<=n;i++){
			for(int j=max(i-900+1,1ll);j<=i;j++)
				ckmax(answer,make_pair((sum[i]-sum[j-1])*(sum[i]-sum[j-1]),i-j+1));
		}
		if(answer.fi==0) puts("0 1");
		else{
			int gcd=__gcd(answer.fi,answer.se);
			printf("%lld %lld\n",answer.fi/gcd,answer.se/gcd);
		}
		return 0;
	}
	sz=245,tot=(n-1)/sz+1;
	for(int i=1;i<=n;i++) block[i]=(i-1)/sz+1;
	for(int i=1;i<=tot;i++) L[i]=(i-1)*sz+1,R[i]=i*sz,blsum[i].fi=0,blsum[i].se=1;R[tot]=n;
	for(int i=1;i<=n;i++) solve(i);
	for(int i=1;i<=m;i++){
		if(ans[i].fi==0) puts("0 1");
		else{
			int gcd=__gcd(ans[i].fi,ans[i].se);
			printf("%lld %lld\n",ans[i].fi/gcd,ans[i].se/gcd);
		}
	}
	return 0;
}
/*
5
-962 -445 -613 -9 920
3
1 5
3 5
1 3
*/
/*
4080400 3
846400 1
4080400 3
*/
```

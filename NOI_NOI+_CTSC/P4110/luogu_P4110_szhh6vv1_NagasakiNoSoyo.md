>忘れない この景色をずっと **_永远不会忘记 这幅景色_**
>
>もう二度と離れないように **_拜托也不要再离开我_**
>
>いつまでも眩しく **_将那始终耀眼的_**
>
>強く握り返した 光 **_光紧握在手中_**

考虑若我们确定了一个顺序，如何计算出其期望天数。根据期望的线性性，可以把贡献拆到相邻的两天上，答案即为：

$$
\begin{aligned}
&\quad\sum_{i=2}^np_{i-1}(1-p_i)\\
&=\sum_{i=1}^{n-1}p_i-\sum_{i=1}^{n-1}p_ip_{i+1}
\end{aligned}
$$

若固定选的 $p_i$ 可重集合不变，则要最小化后面一个和式，根据排序不等式顺序和 $\leq$ 乱序和，可以得到 $p$ 一定不降，这样是最优的。

所以我们对原序列 $p_i$ 排序，选的就是一个子序列。而且经过一些观察可以发现第一个和最后一个必选。这启发我们思考中间该怎么选。

假设我们固定 $p_{i-1}=a,p_{i+1}=b$，考虑 $p_i=x$ 怎么选。就是要最小化：

$$
\begin{aligned}
&\quad a(1-x)+x(1-b)\\
&=a+[1-(a+b)]x
\end{aligned}
$$

显然只需要考察 $a+b$ 与 $1$ 的大小关系。而 $p$ 是递增的，所以 $a+b$ 也是递增的，那么一定存在一个 $a+b$ 关于 $1$ 的大小的分界点。那么我们选的 $p_i$ 就一定满足是选一段前缀和一段后缀。

枚举。直接双指针和前缀和优化一下就行。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define double long double
typedef pair<int,int> pii;
#define fi first
#define se second
#define mp make_pair
#define pb push_back
const int N=2e5+10,INF=0x3f3f3f3f3f3f3f3f,mod=1e9+7;
int n,k,o[N];
struct P{
	double p;
	int c;
}a[N];
double prep[N],sufp[N];
double calc(int l,int lp,int r,int rp){
	double res=0;
	res+=prep[l-1]+sufp[r+1];
	if(l>1)res+=a[l-1].p*(1-a[l].p);
	res+=+a[l].p*(1-a[l].p)*(lp-1);
	if(r<n)res+=a[r].p*(1-a[r+1].p);
	res+=a[r].p*(1-a[r].p)*(rp-1);
	res+=a[l].p*(1-a[r].p);
	return res;
}
void solve(){
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		int x,y;
		char ch;
		cin>>x>>ch>>y>>a[i].c;
		a[i].p=1.0*x/y;
		if(a[i].c==0){
			n--,i--;
		}
	}
	if(k==1){
		puts("0.000000");
		return;
	}
	sort(a+1,a+1+n,[](P x,P y){return x.p<y.p;});
	for(int i=1;i<=n;i++)prep[i]=prep[i-1]+a[i-1].p*(1-a[i].p)+a[i].p*(1-a[i].p)*(a[i].c-1);
	sufp[n+1]=0;
	a[n+1].p=1;
	for(int i=n;i>=1;i--){
		sufp[i]=sufp[i+1]+a[i].p*(1-a[i].p)*(a[i].c-1);
		if(i<n)sufp[i]+=a[i].p*(1-a[i+1].p);
	}
	double ans=1e9;
	int l,lp,ls,r,rp,rs;
	l=1,lp=1,ls=1;
	r=n,rs=0;
	while(rs+a[r].c<(k-1)){
		rs+=a[r].c;
		r--;
	}
	rp=(k-1)-rs;
	ans=min(ans,calc(l,lp,r,rp));
	while(!(r==n&&rp==1)){
		int mn=min(a[l].c-lp,rp-1);
		if(mn){
			lp+=mn,rp-=mn;
		}else{
			if(a[l].c==lp)l++,lp=1;
			else lp++;
			if(rp==1)r++,rp=a[r].c;
			else rp--;
		}
		ans=min(ans,calc(l,lp,r,rp));
	}
	printf("%.6Lf\n",ans);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int t;cin>>t;
	while(t--)solve();
	return 0;
}
```

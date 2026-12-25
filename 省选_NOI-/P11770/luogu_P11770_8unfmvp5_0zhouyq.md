赛时乍一看没什么思路，那就从暴力开始。

显然其实某级窗沿上只有最大的那团雪有用。记 $f_i$ 为第 $i$ 级窗沿上最大的那团雪的体积。显然 $f_1=1$。从 $1$ 枚举到 $n$，每级窗沿向后更新。于是就打出这份暴力代码。获得 $15$ 分的成绩。时间复杂度 $O(Tn\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll f[2000005],frm[2000005],ans;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	ll T;
	cin>>T;
	f[1]=1;
	while(T--){
		ll n;
		cin>>n;
		for(ll i=2;i<=n;i++) f[i]=n-i+2,frm[i]=1;
		for(ll i=2;i<=n;i++){
			ll k=n/i-1;
			for(ll j=i*2;j<=n;j+=i){
				if(f[j]<f[i]+(k-(j-i)/i+1)){
					f[j]=f[i]+(k-(j-i)/i+1);
					frm[j]=i;
				}
			}
		}
		ans=1;
		for(ll i=2;i<=n;i++){
			ans+=f[i];
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```

顺手记录一下每级窗沿最大的雪团从哪里来（也就是上面的 $frm_i$）。~~通过打表~~注意到 $\frac{i}{frm_i}$ 是一个大质数，且为 $i$ 的因数。合理猜测 $\frac{i}{frm_i}$ 的结果为 $i$ 的最大质因子 $maxx_i$。

证明一下：如果设 $x= \prod _{i=1}^{k}p_i^{c_i}$，其中 $p_i$ 为质数。显然的是，$x$ 一定从某一个 $\frac{x}{p_i}$ 转移过来。则 $f_x=\max_{i=1}^{k}{f_{\frac{x}{p_i}}+\frac{n}{\frac{x}{p_i}}-p_i}$。想要 $f_x$ 尽量大，首先最后的 $-p_i$ 可以放在最后一起求和，不用管。可以理解为，每一步，$f_x$ 会加上 $\frac{1}{\frac{x}{p_i}}$（把 $\frac{n}{\frac{x}{p_i}}$的分子 $n$ 提到外面去），然后 $x$ 变为 $\frac{x}{p_i}$。直到 $x=1$ 时结束。每一步想变大，则 $\frac{x}{p_i}$ 越小越好。那每一步取最大的 $p_i$ 就是最优解。贪心是正确的，因为 $\frac{x}{p_i}$ 是 $x$ 的一个因子。当 $\frac{x}{p_i}$ 取最小时，下一步的 $x$ 也更小，下一步的 $\frac{x}{p_i}$ 也是更小的。

于是，就可以线性筛出每个数的最大因子 $maxx_i$。打出如下代码，其中的 $num_i$ 即为 $\frac{i}{maxx_i}$ 的结果，$minx_i$ 为 $i$ 的最小因子 。获得 $50$ 分的成绩。时间复杂度 $O(Tn)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll f[2000005],ans;
int minx[2000005],maxx[2000005],num[2000005];
vector<int> p;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int T;
	cin>>T;
	f[1]=1;
	minx[1]=maxx[1]=1;
	for(int i=2;i<=2000000;i++){
		if(minx[i]==0){
			minx[i]=maxx[i]=i;
			p.push_back(i);
		}
		else maxx[i]=max(maxx[i/minx[i]],minx[i]);
		for(auto x:p){
			if(i*x>2000000) break;
			if(minx[i*x]==0) minx[i*x]=x;
			if(i==i/x*x) break;
		}
		num[i]=i/maxx[i];
	}
	f[1]=1;
	while(T--){
		ll n;
		cin>>n;
		ans=1;
		for(int i=2;i<=n;i++){
			f[i]=f[num[i]]+n/num[i]+1-maxx[i];
			ans+=f[i];
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```

推一下柿子，可以得到转移式：$f_i=f_{num_i}+\frac{n}{num_i}+(maxx_i-1)$。然后我就卡住了。

注意到，原题并没有强制在线。那我们就离线下来操作。将询问的 $n$ 排序，从小到大解决。考虑 $n$ 增加一时答案如何改变。

对于 $1$ 到 $n-1$ 的部分，如果 $num_i$ 是 $n$ 的因子，那么 $\frac{n}{num_i}$ 的部分会加一。所以对于所有满足 $num_{i}\mid n$ 的 $i$ ，$f_i$ 增加一。同样的，如果 $f_{num_i}$ 增加了一，那么 $f_i$ 也会增加一。也就是说所有满足 $num_{num_i}\mid n$ 的 $i$，$f_i$ 也会增加一。以此类推。考虑边界条件，将 $num_1$ 设置为正无穷即可。对 $num_i$ 设置一个桶进行计数。由于在数据范围内一个数至多进行 $21$ 次操作 就会变成正无穷，所以只需要开 $20$ 个桶分别计数即可。下面称 $tot_{j,i}$ 为第 $j$ 个桶的第 $i$ 位。暴力枚举 $n$ 的所有因数 $x$，加上 $\sum_{i=1}^{20}tot_{i,x}$ 即可。

对于 $n$ ，我们可以暴力递归解决 $f_n$ 的初始值问题。并将这个值加在答案上。最后将这个 $n$ 造成的影响加在桶上。

就可以写出如下代码，获得 $80$ 分的成绩。由于从 $1$ 到 $n$ 的因数个数之和为 $nlnn$ 级别的，时间复杂度 $O(n\ln n\log n+T\log T)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll nans=1;
int minx[2000005],maxx[2000005],num[2000005],tot[20][2000005],cf[20],dd,n=1;
vector<int> p,ys[2000005];
struct node{
	int n,t;
	ll ans;
}q[500005];
bool cmp(node a,node b){
	return a.n<b.n;
}
bool cmp2(node a,node b){
	return a.t<b.t;
}
int get_f(int x){
	if(x==1) return 1;
	return get_f(num[x])+n/num[x]-maxx[x]+1;
}
void dfs(int h,int now){
	if(h==ys[n].size()){
		for(int i=0;i<20;i++) dd+=tot[i][now];
	}
	else{
		for(int j=0;j<=cf[h];j++){
			dfs(h+1,now);
			now=now*ys[n][h];
		}
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int T;
	cin>>T;
	minx[1]=maxx[1]=1;
	num[1]=2000001;
	for(int i=2;i<=2000000;i++){
		if(minx[i]==0){
			minx[i]=maxx[i]=i;
			p.push_back(i);
			ys[i].push_back(i);
		}
		else{
			maxx[i]=max(maxx[i/minx[i]],minx[i]);
			ys[i]=ys[i/minx[i]];
			if(i/minx[i]%minx[i]!=0) ys[i].push_back(minx[i]);
		}
		for(auto x:p){
			if(i*x>2000000) break;
			if(minx[i*x]==0) minx[i*x]=x;
			if(i==i/x*x) break;
		}
		num[i]=i/maxx[i];
	}
	for(int i=1;i<=T;i++){
		cin>>q[i].n;
		q[i].t=i;
	}
	sort(q+1,q+T+1,cmp);
	for(int i=1;i<=T;i++){
		while(n<q[i].n){
			n++;
			int lnn=n;
			for(int j=0;j<ys[n].size();j++){
				while(lnn/ys[n][j]*ys[n][j]==lnn){
					lnn/=ys[n][j];
					cf[j]++;
				}
			}
			dd=0;
			dfs(0,1);
			for(int j=0;j<ys[n].size();j++) cf[j]=0;
			nans=nans+dd;
			nans=nans+get_f(n);
			int now=n,cnt=0;
			while(num[now]<=n){
				tot[cnt][num[now]]++;
				now=num[now];
				cnt++;
			}
		}
		q[i].ans=nans;
	}
	sort(q+1,q+T+1,cmp2);
	for(int i=1;i<=T;i++) cout<<q[i].ans<<"\n";
	return 0;
}
```

我一开始以为这应该能过，但是最后一个子任务平均超时了 $0.07$ 秒，结果就开始卡常。把两个将询问排序的过程改成了桶。此时就应该能过了。（然而我还是超时了一丢丢）

突然发现对 $tot$ 查询时只关心第二维，那我们将 $tot$ 数组去掉第一维，压缩成一维。时间复杂度变为 $O(n\ln n+n\log n+T)$，可以 $100$ 分了。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll nans=1,ans[2000005];
int minx[2000005],maxx[2000005],num[2000005],tot[2000005],dd,n=1,pcnt,p[200000];
short siz,cf[20];
vector<int> ys[2000005];
struct node{
	int n,t;
	ll ans;
}q[500005];
bool cmp(node a,node b){
	return a.n<b.n;
}
int get_f(int x){
	if(x==1) return 1;
	return get_f(num[x])+n/num[x]-maxx[x]+1;
}
void dfs(short h,int now){
	if(h==siz) dd+=tot[now];
	else{
		for(short j=0;j<=cf[h];j++){
			dfs(h+1,now);
			now=now*ys[n][h];
		}
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int T;
	cin>>T;
	minx[1]=maxx[1]=1;
	num[1]=2000001;
	for(int i=2;i<=2000000;i++){
		if(minx[i]){
			maxx[i]=max(maxx[i/minx[i]],minx[i]);
			ys[i]=ys[i/minx[i]];
			if(i/minx[i]/minx[i]*minx[i]!=i/minx[i]) ys[i].push_back(minx[i]);
		}
		else{
			minx[i]=maxx[i]=i;
			ys[i].push_back(i);
			p[++pcnt]=i;
		}
		for(int j=1;j<=pcnt&&i*p[j]<=2000000;j++){
			if(minx[i*p[j]]==0) minx[i*p[j]]=p[j];
			if(i==i/p[j]*p[j]) break;
		}
		num[i]=i/maxx[i];
	}
	for(int i=1;i<=T;i++){
		cin>>q[i].n;
		q[i].t=i;
	}
	sort(q+1,q+T+1,cmp);
	for(int i=1;i<=T;i++){
		while(n<q[i].n){
			n++;
			siz=ys[n].size();
			int lnn=n;
			for(int j=0;j<siz;j++){
				while(lnn/ys[n][j]*ys[n][j]==lnn){
					lnn/=ys[n][j];
					cf[j]++;
				}
			}
			dd=0;
			dfs(0,1);
			for(int j=0;j<siz;j++) cf[j]=0;
			memset(cf,0,siz*sizeof(short));
			nans+=dd;
			nans+=get_f(n);
			int cnt=0;lnn=n;
			while(num[lnn]<=n){
				tot[num[lnn]]++;
				lnn=num[lnn];
				cnt++;
			}
		}
		ans[q[i].t]=nans;
	}
	for(int i=1;i<=T;i++) cout<<ans[i]<<"\n";
	return 0;
}
```

谁说退火不能过。

分享一个退火做法，是我和另一个[同学](https://www.luogu.com.cn/user/478461)玩出来的。

首先看完题，又是奇怪的计算贡献方式，又是提交答案，感觉非常像退火，然后让我们把答案跑出来就好。

所以你可以光速写出来一个很基础的退火算法，大概每个点都跑 $100$ 次，降温降快点，你就获得了 $49$ 分，只通过了 $1,2,4,5$ 四个测试点，看了看 $3$，应该是待会留给我特意构造答案的点，先不管。

接下来尝试改变参数，大概调了调，还是无法通过第六个测试点，然后可以干这么一件事：用上一次退火跑出来的东西与答案取最优之后，再用这个答案去跑模拟退火，相当于是迭代答案，然后就通过了第六个点。

第七个点比较困难了，我先进行了这样的操作：先用降温快的参数跑 $100$ 轮，再用降温慢的策略跑下去，加上去的确有用，但是依然无法通过。

然后你发现问题是现在的局面可能进入了一个死胡同，很难使用退火产生更优的局面，于是我们手动更新，直接随机交换 $20$ 组位置，然后继续退火，通过调参，直接通过测试点 $7,8,9,10$！而且貌似如果我继续跑下去答案还会更大/qiang。

至于第三个点，直接猜测结论，把 $1000$ 放到 $1000$ 的位置上，左右轮流填下去即可，大概会有一个形如 $...996,998,1000,999,997...$ 的局面。

跑出来刚好摸到了答案，然后过了。

放一下跑出来第十个点的程序：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int a[100005],n;
ll s=0;
int p[100005];
ll ans,Ans[100005];
int le[100005],re[100005],cnt; 
ll suan(int x){
	return 1ll*p[x]*a[p[x]]*a[p[le[x]]]*a[p[re[x]]];
}
mt19937 rd(time(NULL));
uniform_real_distribution<double>gen(0,1);
double P(){
	return gen(rd);
}
void solve(){
	double tm=cnt<=100?1e3:1e5;
	for(int i=1;i<=n;i++){
		p[i]=Ans[i];
	}
	if(cnt>100)
		for(int i=1;i<=5;i++){
			swap(p[rd()%n+1],p[rd()%n+1]);
		}
	s=0;
	for(int i=1;i<=n;i++){
		s+=suan(i);
	}
	while(tm>(cnt<=100?1e-3:1e-5)){
		int x,y;
		x=rd()%n+1;y=rd()%n+1;
		while(x==y){
			x=rd()%n+1;
			y=rd()%n+1;
		}
		vector<int> S;
		S.push_back(le[x]);
		S.push_back(x);
		S.push_back(re[x]);
		S.push_back(le[y]);
		S.push_back(y);
		S.push_back(re[y]);
		#define all(S) (S).begin(), (S).end()
		sort(all(S)),S.erase(unique(all(S)),S.end());
		ll nxt=s;
		for(int u:S) nxt-=suan(u);
		swap(p[x],p[y]);
		for(int u:S) nxt+=suan(u);
		if(exp((nxt-s)/tm)<P()){
			swap(p[x],p[y]);
		}
		else s=nxt;
		tm=tm*(cnt<=100?0.9999:0.99999);
	}
}
signed main(){
	freopen("10.in","r",stdin);
	freopen("10.out","w",stdout);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=n;i++){
		le[i]=i-1;
		re[i]=i+1;
		if(i==1) le[i]=n;
		if(i==n) re[i]=1;
		Ans[i]=i;
	}
	p[1000]=1000;
	int r=le[1000],l=re[1000];
	int num=999;
	while(!p[l]&&!p[r]){
		p[r]=num;num--;
		r=le[r];
		
		if(p[r]) break;
		p[r]=num;num--;
		r=le[r];
		
		p[l]=num;num--;
		l=re[l];
		
	}
	while(ans<200495008992328){
		solve();
		if(s>ans){
			ans=s;
			for(int j=1;j<=n;j++){
				Ans[j]=p[j];
			}
		}
		++cnt;
		if(cnt%5==0){
			cerr<<ans<<'\n';
		}
	}
	cerr<<ans<<'\n';
	for(int i=1;i<=n;i++){
		cout<<Ans[i]<<' ';
		p[i]=Ans[i];
	}
} 
```

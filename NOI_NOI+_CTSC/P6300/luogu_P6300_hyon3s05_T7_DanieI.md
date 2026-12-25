厉害题。

我们设长度为 $i$ 的木棍的出现的次数为 $cnt_i$。

那么，长度为 $x$ 的木棍最多就能拼出 $\lfloor \frac{\sum\limits_{i=1}^{x-1} \min(cnt_i,cnt_{x-i})}{2} \rfloor$ 个，因为我们要减去重复的部分，且对于 $i=x-i$ 的情况，我们也应该只取一半。

直接找可以获得 $40$ 分的高分。

:::error[部分分代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=2e6+5;
int a[N],cnt[N],now[N],idx;
map<int,bool> mp;

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

signed main(){
	int n,m;cin>>n>>m;
	for(int i=1;i<=n;i++) a[i]=read(),cnt[a[i]]++;
	if(n>m){//用 m 做
		int ans=-2e9,tmp;
		for(int i=2;i<=2*m;i++){
			int now=0;
			for(int j=1;j<i;j++) now+=min(cnt[j],cnt[i-j]);
			now/=2;if(ans<now) ans=now,tmp=i;
		}
		cout<<ans<<" "<<tmp;
	}else{//用 n 做
		int ans=-2e9,tmp;
		for(int i=1;i<=n;i++)
			for(int j=i;j<=n;j++)
				if(!mp.count(a[i]+a[j])) mp[a[i]+a[j]]=1,now[++idx]=a[i]+a[j];
		sort(now+1,now+idx+1);
		for(int i=1;i<=idx;i++){
			int res=0;
			for(int j=1;j<now[i];j++) res+=min(cnt[j],cnt[now[i]-j]);
			res/=2;if(ans<res) ans=res,tmp=now[i];
		}
		cout<<ans<<" "<<tmp;
	}
	return 0; 
}
```
:::

然后就是这题超级神的地方：$\min(a,b)=\sum\limits_{k=1}^{+ \infty} [a \ge k] \times [b \ge k]$。

所以，$\lfloor \frac{\sum\limits_{i=1}^{x-1} \min(cnt_i,cnt_{x-i})}{2} \rfloor=\lfloor \frac{\sum\limits_{i=1}^{x-1} \sum\limits_{k=1}^{+ \infty} [cnt_i \ge k] \times [cnt_{x-i} \ge k]}{2} \rfloor$。

我们改变枚举顺序，先去枚举 $k$。

所以，式子可以化为 $\lfloor \frac{ \sum\limits_{k=1}^{+ \infty} \sum\limits_{i=1}^{x-1}  [cnt_i \ge k] \times [cnt_{x-i} \ge k]}{2} \rfloor$。

而 $i$ 和 $x-i$ 的格式非常像卷积。

所以我们可以使用 FFT 求出单个的 $\lfloor \frac{ \sum\limits_{k=1}^{+ \infty} \sum\limits_{i=1}^{x-1}  [cnt_i \ge k] \times [cnt_{x-i} \ge k]}{2} \rfloor$，每一次的时间复杂度为 $O(m \log m)$。

欸不对啊？那总时间复杂度不是 $O(nm \log m)$ 吗？这不是负优化吗？

---

更神的地方来了——我们发现 $cnt_i \ge k$ 的结构本质是出现次数。

而做过[盼君勿忘](https://www.luogu.com.cn/problem/P5072)的都知道，出现次数一般可以采用根号分治处理，因为出现次数大了一般可以通过暴力实现。

在这里可行吗？

是可行的。

我们定义一个阈值 $K$。

对于前半部分，我们使用 FFT 求解，时间复杂度为 $O(K m \log m)$。

对于后半部分，最多也就 $\frac n K$ 个数，我们直接暴力去做，时间复杂度为 $O(\frac{n^2}{K^2})$。

平衡一下时间复杂度，有 $K m \log m=\frac{n^2}{K^2}$，解得 $K=\sqrt[3]{\frac{n^2}{m \log m}}$，时间复杂度可以平衡到 $O(\sqrt[3]{n^2m^2\log^2 m})$。

实际上，因为 FFT 常数比较大，$K$ 还可以略微调小。

但是，很诡异的是，我把 $K$ 开到 $15$ 之后跑得飞快。

甚至，最优阈值，是 $2$？

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=4e5+5;
vector<int> v;//出现次数 > B 的数
int cnt[N],ans[N],len,n,m;
namespace FFT{//FFT
	static const double pi=acos(-1.0);
	struct Complex{double x,y;}A[N];
	inline Complex operator + (Complex x,Complex y){return (Complex){x.x+y.x,x.y+y.y};}
	inline Complex operator - (Complex x,Complex y){return (Complex){x.x-y.x,x.y-y.y};}
	inline Complex operator * (Complex x,Complex y){return (Complex){x.x*y.x-x.y*y.y,x.x*y.y+x.y*y.x};}

	inline void FFT(int len,Complex *a,int op){
		if(len<=1) return;int cnt1=0,cnt2=0;
		Complex A1[(len>>1)+5],A2[(len>>1)+5];
		for(int i=0;i<len;i++){
			if(i&1) A2[cnt2++]=a[i];
			else A1[cnt1++]=a[i];
		}
		FFT(len>>1,A1,op);FFT(len>>1,A2,op);
		Complex now={cos(2*pi/len),op*sin(2*pi/len)},tmp={1,0};
		for(int i=0;i<(len>>1);i++){
			a[i]=A1[i]+tmp*A2[i];
			a[i+(len>>1)]=A1[i]-tmp*A2[i];
			tmp=tmp*now;
		}
	}

	inline void solve(int k){
		for(int i=0;i<len;i++) A[i]=(Complex){0,0};//清空
		for(int i=0;i<m;i++) A[i]=(Complex){double(cnt[i+1]>=k),0};//按照当前要求的情况下，A[i] 的值
		FFT(len,A,1);
		for(int i=0;i<len;i++) A[i]=A[i]*A[i];
		FFT(len,A,-1);
		for(int i=0;i<len;i++) ans[i+2]+=(int)round(A[i].x/len);//记录对应贡献，我们是 cnt[1] -> A[0]，所以 A[i] -> A[i+2]
	}
};
using namespace FFT;

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

signed main(){
	cin>>n>>m;len=(1<<((int)log2(m+m)+1));int B=15;
	// int B=(int)pow(n*n-(m*log2(m)),1.0/3.0);
	for(int i=1;i<=n;i++) cnt[read()]++;
	for(int i=1;i<=B;i++) solve(i);//前半段 FFT 处理
	for(int i=1;i<=m;i++)
		if(cnt[i]>B) v.push_back(i);
	for(int i=0;i<v.size();i++)
		for(int j=0;j<v.size();j++)
			ans[v[i]+v[j]]+=min(cnt[v[i]],cnt[v[j]])-B;//后半段暴力处理，注意这里要减去前面已经得到的 B
	for(int i=0;i<len;i++) ans[i]/=2;//注意这里要除以2
	int res=-1,tmp=0;
	for(int i=0;i<len;i++)
		if(res<ans[i]) res=ans[i],tmp=i;
	cout<<res<<" "<<tmp;
	return 0; 
}
```
:::

# P8684 灵能传输

### 题意概括

有 $n$ 个元素，每个元素大小为 $a_{i}$。我们可以对 $\forall a_{i} ( i \in [1,n] \cap \mathbb{Z})$ 进行操作，操作会产生以下影响： $a_{i-1} \gets a{i-1}+a_{i},a_{i} \gets -a_{i},a_{i+1} \gets a_{i+1}+a_{i}$。

我们可以进行无数次操作，要求最小化 $\max\limits_{i=1}^n\{|a_i|\}$ 并求得最小值。

### 思路简析

我们首先就要考虑每次操作对整个序列带来的影响。显然能够发现将原序列求前缀和后的性质：每次操作只会交换 $s_{i-1}$ 与 $s_{i}$ 的位置。

从逻辑上讲，首先我们每次传递显然不会改变 $s_{i+1}$ 的值，而 $s_{i-1}$ 加上了一个 $a_{i}$ ，所以 $s_{i}$ 会先因为本身减去 $2a_{i}$，再由于 $s_{i-1}'\to s_{i-1}+a{i}$ 而最终减去 $a_{i}$，从而实现两者的交换。

数学上的证明如下：
$$
s_{i-1}':s_{i-2}+a_{i-1} \to s_{i-2}+a_{i-1}+a_{i}=s_{i}\\
s_{i}':s_{i-2}+a_{i-1} \to s_{i-2}+a_{i-1}+a_{i}-a_{i}=s_{i-1}\\
s_{i+1}':s{i-2}+a_{i-1}+a_{i}+a_{i+1}+a_{i}+a_{i}-2a_{i}=s_{i+1}\\
$$
知道这个性质之后，我们接着考虑如何使得操作后最小化 $\max\limits_{i=1}^n\{|a_i|\}$ ，也就是序列 $s$ 的极差（取绝对值）。

首先不妨令 $s_{0} \le s{n}$。

一个显然的贪心策略就是让序列单调递增。

但是由于我们不能交换 $s_{n}$，导致 $s_{n}$ 的大小不定，可能反而会最大化序列极差。

于是我们考虑转变策略。

因为我们不知道 $s_{n}$ 的大小，我们可以考虑将整个序列分成两半。

让左半侧形成一个山谷状的单峰函数，右半侧形成一个山峰状的单峰函数（当然分别形成单增和单减形的函数也行）。

因为 $s_{0}\le s_{n}$，我们可以选取到第一个 $\ge s_{0}$ 的$s_{i}$，从 $s_{0}$ 到 $s_{i}$ 形成山谷状，从 $s_{i}$ 到 $s_{n}$ 形成山峰状。图像大概如下：

![有点潦草，见谅](https://cdn.luogu.com.cn/upload/image_hosting/t0oqj3fi.png?x-oss-process=image)

思路有了，那么实现就很简单了。

我们只需要将两段分别处理即可，每次向中间插入元素时保证插入当前离极值点较远的一侧即可。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6+5;
inline ll read()
{
	ll x=0,f=1;
	char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')f=-1;ch=getchar();}
	while(isdigit(ch)){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
ll T;
ll n,pos;
ll num[N],sum[N];
ll ans[N];
ll lpos,rpos,lmax,rmax;
void clear(){
	for(int i=1;i<=n;i++){
		ans[i]=0;
	}
}
int main()
{
	T=read();
	while(T--){
		n=read();
		clear(); 
		for(int i=1;i<=n;i++){
			num[i]=read();
			sum[i]=sum[i-1]+num[i];
		}
		if(sum[0]>sum[n])swap(sum[0],sum[n]);
		sort(sum+1,sum+n);
		pos=n;
		for(int i=1;i<n;i++){
			if(sum[i]>=sum[0]){
				pos=i;break;
			}
		}
//		for(int i=0;i<=n;i++){
//			cout<<sum[i]<<' ';
//		}
//		cout<<'\n'<<pos<<'\n';
		ans[0]=sum[0];ans[n]=sum[n];ans[pos]=sum[pos];
		lpos=0,rpos=pos;
		lmax=ans[0],rmax=ans[pos];
		ll maxx=-1;
		for(int i=pos-1;i>0;i--){
			if(lmax<rmax){
				maxx=max(maxx,rmax-sum[i]);
				ans[--rpos]=sum[i];
				rmax=sum[i];
			}
			else{
				maxx=max(maxx,lmax-sum[i]);
				ans[++lpos]=sum[i];
				lmax=sum[i];
			}
		}
		maxx=max(maxx,abs(lmax-rmax)); 
		lpos=pos,rpos=n;
		lmax=ans[pos],rmax=ans[n];
		for(int i=pos+1;i<n;i++){
			if(lmax<=rmax){
				maxx=max(maxx,sum[i]-lmax);
				ans[++lpos]=sum[i];
				lmax=sum[i];
			}
			else{
				maxx=max(maxx,sum[i]-rmax);
				ans[--rpos]=sum[i];
				rmax=sum[i];
			}
		}
		maxx=max(maxx,abs(lmax-rmax)); 
//		for(int i=1;i<=n;i++)cout<<ans[i]<<' ';cout<<'\n';
		
		cout<<maxx<<'\n';
	}
	return 0;
}
/*
1
5
2 -1 2 2 -1 
*/
```

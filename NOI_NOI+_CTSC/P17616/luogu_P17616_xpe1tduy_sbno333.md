赛时细节一直调不对，赛后一小时通过。

如果你没有任何观察，那么考虑暴力枚举两个分界线 $i,j$，表示矩形夹在 $i$ 行到 $j$ 行之间，并且被这两处的点阻断了，然后考虑列最多即可，复杂度在 $O(n^2)$ 到 $O(n^3)$ 不等。

但是我们发现这个点坐标似乎十分优美，我们以任意点作为原点，剩下的点偏移后得到的坐标集合完全相同。

所以 $i$ 是谁我们并不需要枚举，可以钦定 $i=0$。要求上面必须接触 $(0,0)$。

要求第 $0$ 个点卡着我们，枚举下边界，确定下边界后我们的能占领的列形如一个前缀和后缀拼起来，是的这之前没出现过点，也就是不包含这两个端点下，这之前 $xp\bmod n$ 最大最小值。然后乘上行数处理贡献即可。

```cpp
void _main(){
	int n,p;
	cin>>n>>p;
	int ans;
	ans=n;
	int l,r;
	l=r=p;
	for(int i=2;i<n;i++){
		int x;
		x=(i*p)%n;
		ans=max(ans,(n-r+l)*i);
		l=min(l,x);
		r=max(r,x);
	}
	ans=max(ans,(n-r+l)*n);
	cout<<ans<<endl;
}
```

时间复杂度 $O(n)$。

接下来就是数论功底了。

考虑 $l$ 和 $r$ 在 $px\bmod n$ 前缀最大值或者最小值的地方才有贡献意义，于是考虑维护前缀最大值和前缀最小值是谁。

结论：前缀最大值和前缀最小值可以被表示为不超过 $O(\log n)$ 个等差序列。

不过重要的是怎么求。

考虑计算前缀最大值，在 $px<n$ 时，我们 $p,2p,3p\dots\lfloor\frac{n}{p}\rfloor p$，都会贡献，形成等差序列。

接着我们再增加 $p$ 会给前缀最小值贡献，然后继续每次加 $p$。

我们考虑 $n-p$ 到 $n-1$ 这之间，每次进入这个区间后如果比之前这个区间内出现位置都小，那么下次就会创造前缀最小值。另外如果在这个区间出现比之前都大，则立刻创造前缀最大值。

我们加入完第一段的那个等差序列后只需要考虑这个区间内的信息即可。

然后在区间内每次就是倒退 $n\bmod p$，于是转换成了 $p$ 长度内，每次增加 $n\bmod p$ 的问题，根据欧几里得算法，这个东西最多跑 $O(\log n)$ 层。

这里说着简单，不过递归细节很多，比如要记录区间长度，步长，区间走到前缀最小最大值后分别还需要多少步才能真正贡献，正着走还是倒退走，区间内走一步对应实际走多少步，以及每次穿过区间需要额外付出的步数和初始走到这里需要的步数。

然后我们根据递归，每层只会动前缀最大和最小中的一个，并且减少一段等差序列，而且层和层之间的时间单调递增。

于是就转化成 $(n-r+l)$ 这个东西每次减少一个等差序列，求最值。

我们枚举等差序列，考虑在这里的极值可以二次函数 $O(1)$ 计算。

总复杂度 $O(T\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int __int128
const int mod=1000000007;
pair<pair<pair<long long,long long>,long long>,long long> a[1000009];
int inn; 
inline void dg(long long n,long long p,long long x,long long y,long long k,bool fl,long long z,long long g){
	if(p==0){
		return;
	}
    long long c=n/p;
	if(!fl){
		a[++inn]={{{k,y+g},c},p};
		dg(p,n-c*p,x+k+z,y,k*c+z,1,k,g-z);
	}else{
		a[++inn]={{{k,x+g},c},p};
		dg(p,n-c*p,x,k+y+z,k*c+z,0,k,g-z);
	}
}
int read(){
	long long x;
	cin>>x;
	return x;
}
void write(int x){
	if(x>9){
		write(x/10);
	}
	putchar(char(x%10+'0'));
}
void _main(){
	inn=0;
	int n,p;
	n=read(),p=read();
	if(n==1){
		putchar('1'); 
		putchar('\n'); 
		return; 
	}
	int ans;
	ans=2*n;
	dg(n,p,0,0,1,0,0,0);
	long long sum;
	sum=n+p;
	for(int i=1;i<=inn;i++){
		long long r;
		r=a[i].first.second;
		long long k;
		int b;
		k=a[i].first.first.first;
		b=a[i].first.first.second;
		long long p;
		p=a[i].second;
		int a,c;
		a=-p*k;
		c=b*sum+b*p;
		b=(__int128)k*sum+(__int128)k*p-b*p;
		if(-b<=r*2*a){
			ans=max(ans,a*r*r+b*r+c);
		}else if(-b>=2*a){
			ans=max(ans,a+b+c);
		}else{
			int i;
			i=b/(-2*a);
			ans=max(ans,a*i*i+b*i+c);
			i++;
			if(i<=r){
				ans=max(ans,a*i*i+b*i+c);
			}
		}
		/*for(int i=1;i<=r;i++){
			//ans=max(ans,(k*i+b)*(sum-p*i+p));
			ans=max(ans,a*i*i+b*i+c); 
			//b*sum+b*p-(b*p+k*sum+k*p)*i-p*k*i*i 
		}*/
		sum-=p*r;
	}
	write(ans);
	putchar('\n'); 
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	long long t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```

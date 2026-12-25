很不好难写的构造。

发现特殊性质 A 太简单，先做特殊性质 B，并且只求答案，尝试找出一个下界。

考虑最后一个数为了连通必然向前连有一条边，所以需要。

对于每一个数 $a_i$，要么自己向前连，要么后面的数连向自己，我们的最小贡献是 $\min_{j=i}^n a_j$。

注意第一个数自然联通。

于是猜想就是答案是 $\sum_{i=2}^n \min_{j=i}^n a_j$。

交上去能得到 $9$ 分。

考虑构造，我们每一个数都对应一个 $j$，满足 $a_j=\min_{j=i}^n a_j$。且 $j$ 最小，$j$ 随着 $i$ 变小而不变大。

考虑每个可能的 $j$，都对应以自己结尾的一个区间的 $i$，我们称这是一簇，第 $j$ 个位置是簇心，一簇内除了簇心需要单调上升，簇心比第一个数还小。

考虑为了保证不被上一簇连边，一簇要比一簇大，出去簇心的部分是要满足这个要求的，簇心的大小则是需要比上一个非簇心对应的 $p_i$ 小，而比出去这一簇的其他 $p_i$ 大。

此时确实能取到最小值，所以没问题。

考虑带上 $a_i\ge0$，发现可以先找到最后一个 $c$ 满足 $a_c\ge 0$，接着每一个 $a_i\ge0$ 对应的 $p_i$ 单调下降并且剩下的 $c$ 以前的 $i$ 单调上升，$a_i\ge0$ 的 $p_i$ 要比 $a_i<0$ 的 $p_i$ 都小，这样负数吃不到，正数吃满，取到最小，$c$ 后面的按照上个情况方法即可。

我们 $1\sim c$ 形成一个特殊的簇，簇心是 $c$，剩下正常处理即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
int a[1000009];
int p[1000009];
int stk[1000009];
void _main(){
	cin>>n;
	int c;
	c=0;
	int sm;
	sm=0;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		if(a[i]>=0){
			c=i;
		}
		sm+=a[i];
		p[i]=n-i+1;
	}
	if(c==0){
		int inn;
		inn=0;
		int zz;
		zz=-1e18;
		for(int i=n-1;i>=1;i--){
			if(a[i+1]>zz){
				stk[++inn]=i+1;
				zz=a[i+1];
			}
		}
		if(n==1){
			p[1]=1;
		}else{
			for(int i=1;i<stk[inn];i++){
				p[i]=i+1;
			}
			p[stk[inn]]=1;
			
			int lst;
			lst=stk[inn]-1;inn--;
			while(inn){
				p[lst]++;
				p[stk[inn]]=p[lst]-1;
				for(int i=stk[inn+1]+1;i<stk[inn];i++){
					p[i]=p[lst]+1;lst=i;
				}
				inn--;
			}
		}
	}else{
		int zzz;
		zzz=1;int lst;
		lst=0;
		for(int i=c;i>=1;i--){
			if(a[i]>=0){
				p[i]=zzz++;
				lst=i;
			}
		}
		
		for(int i=1;i<=c;i++){
			if(a[i]<0){
				p[i]=zzz++;
				lst=i;
			}
		}
		int inn;
		inn=0;
		int zz;
		zz=-1e18;
		for(int i=n-1;i>=c;i--){
			if(a[i+1]>zz){
				stk[++inn]=i+1;
				zz=a[i+1];
			}
		}
		stk[++inn]=c;
		inn--;
			while(inn){
				p[lst]++;
				p[stk[inn]]=p[lst]-1;
				for(int i=stk[inn+1]+1;i<stk[inn];i++){
					p[i]=p[lst]+1;lst=i;
				}
				inn--;
			}
	}
		int ans;
		ans=0;
		int zz;
		zz=-1e18;
		for(int i=n-1;i>=max(c,1ll);i--){
			zz=max(zz,a[i+1]);
			ans+=zz;
		}
		for(int i=1;i<=c;i++){
			if(a[i]>=0){
				ans+=(i-1)*a[i]; 
			}
		}
		cout<<ans<<endl;
	for(int i=1;i<=n;i++){
		cout<<p[i]<<" ";
	}
	cout<<endl;
}
signed main(){
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```

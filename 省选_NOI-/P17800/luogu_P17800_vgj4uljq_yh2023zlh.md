考前刷小巧思题来了。

---

手玩一下性质 B，发现节点 $n$ 一定为根，否则一些叶子节点的路径值获取不到最高位，定然与获取到最高位的叶子不同。剩下的 $[1,2^k-1]$ 的数，尝试用其中一些拼出 $x\oplus n$（不能拼成直接判否），发现因为 $[1,2^k-1]$ 所有数异或和为 $0$，另外所有数也能拼成 $x\oplus n$。所以构造如下：
![](https://cdn.luogu.com.cn/upload/image_hosting/dz30ivzs.webp)
其中左边链放 $x\oplus n$ 的二进制分解中的数（如 $x\oplus n=19$ 就放 $1$、$2$、$16$），右边放其他数。

---

我们发现这个结构很优啊。考虑找出最大的 $2^k$，使其小于等于 $n$，然后把所有 $[2^k,n]$ 的数放在一条链上，处理完最高位，链末端再分出像上图的两支，利用二进制分解这个强大的东西去凑剩下的。

![](https://cdn.luogu.com.cn/upload/image_hosting/m7o2gvf2.webp)

难受的是，对于最高位的奇偶性，$x$ 和我们构造的链可能不一样。考虑把 $[2^k,n]$ 中的两个放下去，这样就能给它纠正回来。

所以这里需要再手玩一下，把这个结构玩出来：
![](https://cdn.luogu.com.cn/upload/image_hosting/c0sa43fh.webp)

这样是一定可行的，看左右哪边要拼的是偶数，二进制分解它，另一半恰好可行，因为两部分拼起来是 $[2,2^k]$，异或和为 $1$。

这样我们就妙妙地解决了这个问题。

---

实现时需特判 $n=2,3$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+7;
int T,n,x,k,la,f[N];
int topbit(int x){
	x|=x>>1,x|=x>>2,x|=x>>4,x|=x>>8,x|=x>>16;
	return (x+1)>>1;
}
void func(int n,int k,int l,int r,int x){
	for(int i=0;(1<<i)<n;i++){
		if(x>>i&1) f[(1<<i)]=r,r=(1<<i);
	}
	for(int i=1;i<n;i++){
		if(!f[i]&&i!=k) f[i]=l,l=i;
	}
}
void out(){
	cout<<"Yes\n";
	for(int i=1;i<=n;i++) cout<<f[i]<<" ",f[i]=0;
	cout<<'\n';
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n>>x;
		if(n==2){
			if(x==3) cout<<"Yes\n0 1\n";
			else cout<<"No\n";
		}
		else if(n==3){
			if(x==0) cout<<"Yes\n0 1 2\n";
			else cout<<"No\n";
		}
		else{
			if(topbit(x)>topbit(n)){
				cout<<"No\n";continue;
			}
			int s=topbit(n);
			for(int i=0;(1<<i)<=n;i++) k=(1<<i);
			la=0;
			if((x&s)==(n-k+1)%2*s){
				for(int i=n;i>=k;i--) f[i]=la,la=i,x^=i;
				func(k,0,la,la,x),out();
			}
			else if(n-k+1==1) cout<<"No\n";
			else{
				for(int i=n;i>=k+2;i--) f[i]=la,la=i,x^=i;
				f[1]=la,la=1;
				f[k]=f[k+1]=la;
				int lc=x^k^1,rc=x^k;
				if(lc%2==0) func(k,1,k+1,k,lc);
				else func(k,1,k,k+1,rc);
				out();
			}
		}
	}
	return 0;
}
```
:::

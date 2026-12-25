先思考暴力做法：对于每个位置的回文串，直接并查集合并两边相同的字符。还有 $O(n)$ 对不相同的字符（边界外），暴力记录即可。复杂度为 $O(n^2)$。

看到回文串，容易想到 manacher。考虑模仿它，记录当前最大的回文右边界 $R$ 以及它的回文中心 $C$。仍然是放上这张图（假设当前枚举到 $i$，它关于 $C$ 的对称点是 $i'$，这里先考虑 $i'$ 回文范围不超过 $L$ 的情况）：

![](https://cdn.luogu.com.cn/upload/image_hosting/i17wforc.png)

对于一个在 $i'$ 右边且在 $i'$ 它回文范围内的点 $k$，显然我们已经使用并查集合并了 $k$ 和它关于 $i'$ 的对称点 $k'$。又因为 $C$ 也是 $[L,R]$ 的回文中心，那么我们也已经合并了 $k,k'$ 两点关于 $C$ 的对称点，而这两点显然都在 $i$ 的回文范围内且关于 $i$ 对称，那么 $i$ 两边的并查集合并就已经在之前就被处理完成了。于是我们就不需要再次合并，大大优化了复杂度。

对于其他情况（$i'$ 回文范围出了左边界），我们可以类比 manacher，进行暴力扩展合并等其他操作（建议复习 manacher 内容）。复杂度显然和 manacher 一样是线性的。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+5;
int n,fa[N],c[N],m,fl[35],f[N],r;
int h[N],nx[N],to[N],en,a[N],mi;
struct E{int to,nx;}e[N];
void ae(int fr,int to){
	e[++en]={to,h[fr]},h[fr]=en;
}
int fi(int x){
	return (fa[x]==x?x:fa[x]=fi(fa[x]));
}
void mg(int x,int y){
	x=fi(x),y=fi(y);
	if(x!=y)fa[x]=y;
}
signed main(){
	ios::sync_with_stdio(0);
	cin>>n,m=2*n+1;
	for(int i=1;i<=n;i++)cin>>a[i*2];
	for(int i=1;i<n;i++)cin>>a[i*2+1];
	for(int i=1;i<=n;i++)fa[i]=i;
	for(int i=2;i<m;i++){
		f[i]=(i<=r?min(f[mi*2-i],r-i+1):1);
		while(f[i]-1<a[i]){
			f[i]++;
			if((i-f[i]+1)%2==0)
				mg(i-f[i]+1>>1,i+f[i]-1>>1);
		}
		ae(i-f[i]>>1,i+f[i]>>1);
		ae(i+f[i]>>1,i-f[i]>>1);
		if(i+f[i]-1>r)mi=i,r=i+f[i]-1;
	}
	for(int i=1;i<=n;i++){
		if(c[fi(i)])continue;
		for(int j=1;j<=26;j++)fl[j]=0;
		for(int j=h[i];j;j=e[j].nx)
			fl[c[fi(e[j].to)]]=1;
		for(int j=1;j<=26;j++)
			if(fl[j]==0){c[fi(i)]=j;break;}
	}
	for(int i=1;i<=n;i++)
		cout<<char(c[fi(i)]+'a'-1);
	return 0;
}
```

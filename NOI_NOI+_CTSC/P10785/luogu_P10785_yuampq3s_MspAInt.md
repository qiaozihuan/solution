[portal](https://www.luogu.com.cn/problem/P10785)

观察到颜色数很少的部分分，可以想见判定条件：对于 $A_{l\dots r}$ 中的每个颜色（元素值），其所有出现位置 所在集合位置 的集合，都恰有另外一个 $B_{l\dots r}$ 中的颜色的所在集合位置的集合与其等价。

这个信息量有点太庞大了，考虑到哈希可以胜任。

给每个基本集合 $i$ 赋随机权值 $w_i$，则对于颜色 $c$ 出现在 ${p_{c,1},p_{c,2},\dots,p_{c,k}}$ 基本集合，若 $A_{l\dots r}$ 中的 $ac$ 和 $B_{l\dots r}$ 中的 $bc$ 是对应的（$p_{ac}=p_{bc}$），则很大可能有 $(\sum_{i\in p_{ac}}w_i)^3-(\sum_{i\in p_{bc}}w_i)^3=0$，这里使用立方是为了防止出现 $[\{1,1,1\},\{1,1,1\}]=[\{2,2,2\},\{3,3,3\}]$，不然不是一一对应的。

为什么不用平方？因为过不去。事实上，使用平方即使是四哈希也过不了大样例。

显然我们已经可以在端点单位移动的时候维护答案（哈希值的立方和之差）了，由于在固定左端点、右端点右移时答案单调，使用双指针线性维护。

Code（目前可以通过 qoj 数据）：

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;

const int N=6e5+10;
int n,m,q,a[N][3],b[N][3],ha[N],hb[N],w[N],ans[N],mod=998244353,now;

void plua(int i,int k){
	for(int j=0;j<3;j++){
		now=(now-1ll*ha[a[i][j]]*ha[a[i][j]]%mod*ha[a[i][j]]%mod+mod)%mod;
		ha[a[i][j]]=((ha[a[i][j]]+k*w[i])%mod+mod)%mod;
		now=(now+1ll*ha[a[i][j]]*ha[a[i][j]]%mod*ha[a[i][j]]%mod)%mod;
	}
}
void plub(int i,int k){
	for(int j=0;j<3;j++){
		now=(now+1ll*hb[b[i][j]]*hb[b[i][j]]%mod*hb[b[i][j]]%mod)%mod;
		hb[b[i][j]]=((hb[b[i][j]]+k*w[i])%mod+mod)%mod;
		now=(now-1ll*hb[b[i][j]]*hb[b[i][j]]%mod*hb[b[i][j]]%mod+mod)%mod;
	}
}
void add(int i,int k){
	plua(i,k),plub(i,k);
}

signed main(){
	scanf("%d%d%d",&n,&m,&q);
	mt19937 rnd(random_device{}());
	for(int i=1;i<=n;i++)scanf("%d%d%d",&a[i][0],&a[i][1],&a[i][2]);
	for(int i=1;i<=n;i++)scanf("%d%d%d",&b[i][0],&b[i][1],&b[i][2]);
	for(int i=1;i<=n;i++)w[i]=(1ll*rnd()*rnd()%mod+rnd())%mod;
	for(int l=1,r=0;l<=n;l++){
		while(r<=n&&!now)add(++r,1);
		ans[l]=r-1;
		add(l,-1);
	}
	while(q--){int l,r;scanf("%d%d",&l,&r);puts(ans[l]>=r?"Yes":"No");}
	return 0;
}
```

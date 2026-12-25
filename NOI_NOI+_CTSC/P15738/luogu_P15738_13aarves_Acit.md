**思路**

考虑将二分查找的先后关系转成一颗二叉树，点 $i$ 的子树表示二分查询到 $i$ 时对应的区间。设当前在点 $i$，若 $p_i < k$，则应查询 $i$ 的右儿子，若 $p_i > k$，则应查询 $i$ 的左儿子。

在计算 $p_i = k$ 的贡献时，考察根节点到点 $i$ 的路径，设其中有 $u$ 次走左儿子，$v$ 次走右儿子，不难发现此时对答案的贡献（如果可行）为 $A_{n-k}^{u} \times A_{k-1}^{v} \times (n-u-v-1)!$。

因此我们考虑用若干个三元组 $(u,v,d)$ 来刻画这样的树，
其中三元组表示满足走 $u$ 次左儿子，$v$ 次右儿子的节点共有 $d$ 个。

因为树的形态只与点数有关，因而可以通过简单的递推得到，这样的三元组同样可以通过递推得到。三元组的上界是 $O(\log^{2} n)$ 的，因此我们做到了 $O(n \log^{2} n +  T \log^{2} n)$，但这不足以通过此题。

进一步思考，我们发现若树的第 $i$ 层是满的，那么满足走 $u$ 次左（右）儿子的点数就是 $C_{i-1}^{u}$，而这样的二叉树去除最后一层后一定是一棵满二叉树，因此我们可以只维护二叉树最后一层点对应的三元组，这样数量就是 $O(\log n)$的，因此我们做到了 $O(n\log n+T \log^{2}n)$，可以通过。

**Code**

递推时写了排序，所以时间复杂度中第一项多了一个 $\log \log n$。

```cpp
#include<bits/stdc++.h>
#define int long long
//#define U __int128
//#define double long double
#define forr(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
#define PII pair<signed,signed>
#define fi first
#define se second
using namespace std;
const int N=1e6+10,MOD=998244353;
vector<pair<PII,signed> >e[N];
int d[N];
int T,n,k;
int jc[N],ivjc[N];
int ksm(int a,int b){
	int ans=1;
	while(b){
		if(b&1)ans=ans*a%MOD;
		b>>=1;a=a*a%MOD;
	}
	return ans;
}
int inv(int x){return ksm(x,MOD-2);}
void pre(){
	jc[0]=ivjc[0]=1;
	forr(i,1,1000000)jc[i]=jc[i-1]*i%MOD;
	ivjc[1000000]=inv(jc[1000000]);
	roff(i,999999,1)ivjc[i]=ivjc[i+1]*(i+1)%MOD;
}
int A(int x,int y){
	return jc[x]*ivjc[x-y]%MOD;
}
int C(int x,int y){
	return jc[x]*ivjc[y]%MOD*ivjc[x-y]%MOD;
}
signed main() {
	ios::sync_with_stdio(0);
	//freopen("sdsc.in","r",stdin);
	//freopen("sdsc.out","w",stdout);
	pre();
	e[1].push_back({{0,0},1});
	e[2].push_back({{0,1},1});
	d[2]=2;d[1]=1;d[3]=2;
	forr(i,4,1000000)d[i]=d[i/2]+1;
	forr(i,3,1000000){
		int xr=i/2,xl=(i%2==0?i/2-1:i/2);
		if(d[xl]==d[xr]){
			for(auto j:e[xl]){e[i].push_back({{j.fi.fi+1,j.fi.se},j.se});}
			for(auto j:e[xr]){e[i].push_back({{j.fi.fi,j.fi.se+1},j.se});}
			sort(e[i].begin(),e[i].end());
			PII lst={-1,-1};signed cnt=0;
			vector<pair<PII,signed> > tmp;
			for(auto j:e[i]){
				if(j.fi!=lst){
					if(lst.fi!=-1)tmp.push_back({lst,cnt});
					cnt=0;lst=j.fi;
				}
				cnt+=j.se;
			}
			tmp.push_back({lst,cnt});
			e[i]=tmp;
		}
		else for(auto j:e[xr]){e[i].push_back({{j.fi.fi,j.fi.se+1},j.se});}
	}
	cin>>T;
	while(T--){
		cin>>n>>k;
		int ans=0;
		for(auto i:e[n]){
			if(i.fi.fi<=n-k&&i.fi.se<=k-1){
				ans+=A(n-k,i.fi.fi)*A(k-1,i.fi.se)%MOD*jc[n-1-i.fi.se-i.fi.fi]%MOD*1ll*i.se%MOD;
				ans%=MOD;
			}
		}
		forr(i,1,d[n]-1){
			forr(j,0,i-1){
				if(j<=n-k&&i-1-j<=k-1){
					ans+=A(n-k,j)*A(k-1,i-1-j)%MOD*C(i-1,j)%MOD*jc[n-i]%MOD;
					ans%=MOD;
				}
			}
		}
		cout<<ans<<endl;
	}
	return 0;
}
```

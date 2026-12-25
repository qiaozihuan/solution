容易发现 $x$ 是“自由的”等价于 $\mu(x)\not= 0$。区间内自由的有序对个数就是区间内所有有序对个数减去非自由有序对个数。前面的那一部分很好求，难点在于非自由有序对个数。发现若区间内满足 $k^2\mid x_i$ 的 $i$ 有 $c$ 个，则会造成 $\mu(k)\frac{c(c+1)}{2}$ 的贡献（质因子个数为奇数正贡献、否则负贡献，容斥掉多算的情况）。由于 $k$ 只有 $O(\sqrt V)$ 种取值，所以用树状数组维护一下就好了。

时间复杂度 $O(n\sqrt V \log n)$。
```cpp
#include<bits/stdc++.h>
#define lowbit(x) x&-x
using namespace std;
const int N=3e5+5,V=1e4,B=100;
int n,m,a[N],mu[B+10],p[B+10],cnt;
bool vis[B+10];
char op;
int l,r,x;
long long ans;
int tr[N][B];
void add(int x,int loc,int k) {
    while(x<=n) {tr[x][loc]+=k;x+=lowbit(x);}
}
int qsm(int x,int loc) {
    int ans=0;
    while(x>=1) {ans+=tr[x][loc];x-=lowbit(x);}
    return ans;
}
void init() {
	mu[1]=1;
	for(int i=2;i<=B;i++) {
		if(!vis[i]) {
			p[++cnt]=i;
			mu[i]=-1;
		}
		for(int j=1;i*p[j]<=B;j++) {
			int c=i*p[j];
			vis[c]=1;
			if(i%p[j]==0) {
				mu[c]=0;
				break;
			} else mu[c]=-mu[i];
		}
	}
}
int main() {
	cin>>n>>m;
	init();
	for(int i=1;i<=n;i++) scanf("%d",&a[i]);
	for(int i=1;i<=n;i++) {
		for(int j=1;j<=B;j++) {
			int c=j*j;
			if(a[i]%c==0) add(i,j,1);
		}
	}
	for(int i=1;i<=m;i++) {
		cin>>op;
		if(op=='U') {
			scanf("%d %d",&l,&x);
            for(int j=1;j<=B;j++) {
				int c=j*j;
				if(a[l]%c==0) add(l,j,-1);
			}
			a[l]=x;
			for(int j=1;j<=B;j++) {
				int c=j*j;
				if(a[l]%c==0) add(l,j,1);
			}
		} else {
			scanf("%d %d",&l,&r);
			ans=0;
			for(int j=1;j<=B;j++) {
                int c=qsm(r,j)-qsm(l-1,j);
				ans+=1ll*(1ll*c*(c+1)/2)*mu[j];
			}
			printf("%lld\n",ans);
		}
	}
}
```

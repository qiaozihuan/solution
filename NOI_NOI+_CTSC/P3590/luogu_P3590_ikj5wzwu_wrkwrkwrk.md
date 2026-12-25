随机化。

同种字符做法显然。

考虑对 $3$ 个相等关系标识 $\pm 1$ 后求前缀和。

然后考虑枚举 $r$，对每个要求出最小的 $l$ 满足没有任何一个前缀和是相等的。

考虑把值域压缩到 $0/1$，对一个最优解求到的概率是 $\frac 1 {2^3}$，直接随机 $50$ 次即可，失败概率为 $(\frac 7 8)^{50} <2‰$。

```cpp
#include<bits/stdc++.h>
using namespace std;
mt19937 rnd;
char c[1000006];
int bc[1000006],cs[1000006],sb[1000006];
int bbc[1000006],ccs[1000006],ssb[1000006];
int n;
void build(int a[],int b[]){
	vector<int>cl(2*n+10,-1);
	for(int i=0;i<=n;i++){
		if(cl[a[i]+n]==-1)cl[a[i]+n]=rnd()%2;
		b[i]=cl[a[i]+n];
	}
}
int fc[8];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>c[i];
	for(int i=1;i<=n;i++){
		bc[i]=bc[i-1];
		cs[i]=cs[i-1];
		sb[i]=sb[i-1];
		if(c[i]=='B'){
			bc[i]++;	
			sb[i]--;
		}else if(c[i]=='C'){
			cs[i]++;
			bc[i]--;
		}else if(c[i]=='S'){
			sb[i]++;
			cs[i]--;
		}
	}
	int ans=1;
	for(int test=1;test<=50;test++){
		build(bc,bbc);
		build(cs,ccs);
		build(sb,ssb);
		memset(fc,0x3f,sizeof(fc));
		for(int i=0;i<=n;i++){
			int pmask=(bbc[i]<<2)|(ccs[i]<<1)|ssb[i];
			int wmask=pmask^7;
			ans=max(ans,i-fc[wmask]);
			fc[pmask]=min(fc[pmask],i);
		}
	}
	int cnt=1;
	for(int i=2;i<=n;i++){
		if(c[i]!=c[i-1])cnt=1;
		else cnt++;
		ans=max(ans,cnt);
	}
	cout<<ans<<'\n';
}
```

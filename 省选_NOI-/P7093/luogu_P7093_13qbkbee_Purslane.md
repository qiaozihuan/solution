# Solution

如果当前队列中出现了 $a_{i-1}>a_i<a_{i+1}$，那么 $a_i$ 永远无法合并，不合法。

因此两边都是单增的，可以用二进制数维护他们。

他们和是定值（可以把最大值分派给一个方向），因此只有 $O(\sum a_i)$ 种方案。暴力 $\rm DP$ 即可。

哥们清空清错了，成为了小丑。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1000+10,MAXM=10000+10;
int T,n,c,a[MAXN],pre[MAXN],lst[MAXN][MAXM],hb[MAXM];
bool dp[MAXN][MAXM],frm[MAXN][MAXM];
void output(int n,int s) {
	if(!n) return ;
	output(n-1,lst[n][s]);
	if(frm[n][s]==0) cout<<"l";
	else cout<<"r";
	return ;	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	ffor(i,0,13) hb[1<<i]=(1<<i);
	ffor(i,1,10000) if(!hb[i]) hb[i]=hb[i-1]; 
	while(T--) {
		c++;
		cin>>n;
		ffor(i,1,n) cin>>a[i],pre[i]=pre[i-1]+a[i];
		int tot=pre[n];
		if(tot!=(tot&-tot)) {
			cout<<"no\n";
			continue ;
		}
		ffor(i,1,n) ffor(j,0,tot) dp[i][j]=0;
		dp[0][0]=1;
		ffor(i,0,n-1) {
			if(i) ffor(j,0,pre[i]) if(dp[i][j]) {
				int l=j,r=pre[i]-j;
				assert(hb[l&r]!=hb[l|r]);
				if(l<r) {
					int ll=l+hb[r],rr=r-hb[r];
					dp[i][ll]=1,frm[i][ll]=frm[i][j],lst[i][ll]=lst[i][j];	
				}
				else {
					int ll=l-hb[l],rr=r+hb[l];
					dp[i][ll]=1,frm[i][ll]=frm[i][j],lst[i][ll]=lst[i][j];	
				}
			}
			ffor(j,0,pre[i]) if(dp[i][j]) {
				int l=j,r=pre[i]-j,v=a[i+1];
				if(!l||v<=(l&(-l))) {
					int nl=l+v;
					int h=hb[nl&r];
					if(hb[nl|r]==h) nl+=h;
					dp[i+1][nl]=1,frm[i+1][nl]=0,lst[i+1][nl]=j;
				}
				if(!r||v<=(r&(-r))) {
					int nr=r+v;
					int h=hb[l&nr];
					if(hb[l|nr]==h) l+=h;
					dp[i+1][l]=1,frm[i+1][l]=1,lst[i+1][l]=j;
				}
			}
		}
		if(dp[n][tot]) output(n,tot);
		else if(dp[n][0]) output(n,0);
		else cout<<"no";
		cout<<'\n';
	}
	return 0;
}
```

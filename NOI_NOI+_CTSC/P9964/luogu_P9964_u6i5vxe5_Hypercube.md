套路做法。

设 $f_{l,r}$ 表示操作到只剩 $[l,r]$ 时，在最小化操作次数的前提下答案最小是多少。

显然我们要按长度降序枚举区间，那么区间 $[l,r]$ 只能被 $[l,R]$ 或 $[L,r]$ 转移到，其中 $L<l,R>r$。那么对每个左/右端点开个单调栈，对每个区间预处理最远距离后单调栈上二分即可。

一般来讲单调栈卡不满，所以常数不大。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
typedef long long ll;
typedef double db;
inline ll read() {
	ll x=0,f=1;char ch=getchar();
	while(!isdigit(ch)) {if(ch=='-')f=-1;ch=getchar();}
	while(isdigit(ch)) {x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	return x*f;
}
const int N=5005,inf=0x3f3f3f3f;
int n;
short R[N][N],L[N][N],stk_l[N][N],stk_r[N][N],tp_l[N],tp_r[N];
string s;
struct dp {int num,sum;}f[N][N],ans;
bool operator < (dp x,dp y) {
	if(x.num==y.num) return x.sum<y.sum;
	return x.num<y.num;
}
bool kll(int l1,int r1,int l2,int r2,int tp) {
	if(tp==0) {
		return (dp){f[l1][r1].num,f[l1][r1].sum-(l1+r1)}<(dp){f[l2][r2].num,f[l2][r2].sum-(l2+r2)};
	}
	else {
		return (dp){f[l1][r1].num,f[l1][r1].sum+(l1+r1)}<(dp){f[l2][r2].num,f[l2][r2].sum+(l2+r2)};
	}
}
void ins(int l,int r) {
	while(tp_l[l]>0&&kll(l,r,l,stk_l[l][tp_l[l]],0)) tp_l[l]--;
	stk_l[l][++tp_l[l]]=r;
	while(tp_r[r]>0&&kll(l,r,stk_r[r][tp_r[r]],r,1)) tp_r[r]--;
    stk_r[r][++tp_r[r]]=l;
}
int main() {
    n=read();cin>>s;s=" "+s;s+=" ";
    for(int i=0;i<=n;i++) 
    	for(int j=0;j<=n;j++) 
    		f[i][j]={inf,inf};
    for(int i=1;i<=n;i++) {
    	if(i==1) {
    		for(int j=1;j<=n;j++) L[i][j]=1;
    		continue;
		}
		bool die=false;
		if(s[i]==s[i-2]||s[i-2]==' ') die=true,L[i][i]=i-1;
		else L[i][i]=i-2;
    	for(int j=i+1;j<=n;j++) {
    		if(die) {L[i][j]=L[i][j-1];continue;}
    		if(s[j]==s[(i-1)-(j-(i-1))]||s[(i-1)-(j-(i-1))]==' ') die=true,L[i][j]=L[i][j-1];
    		else L[i][j]=L[i][j-1]-1;
		}
	}
	for(int j=1;j<=n;j++) {
		if(j==n) {
			for(int i=j;i>=1;i--) R[i][j]=n;
			continue;
		}
		bool die=false;
		if(s[j]==s[j+2]||s[j+2]==' ') die=true,R[j][j]=j+1;
		else R[j][j]=j+2;
		for(int i=j-1;i>=1;i--) {
			if(die) {R[i][j]=R[i+1][j];continue;}
			if(s[i]==s[(j+1)+((j+1)-i)]||s[(j+1)+((j+1)-i)]==' ') die=true,R[i][j]=R[i+1][j];
			else {
				R[i][j]=R[i+1][j]+1;
			}
		}
	}
    f[1][n]={1,0};ins(1,n);
    for(int len=n-1;len>=1;len--) {
    	for(int x=1;x+len-1<=n;x++) {
    		int y=x+len-1;
    		int l=1,r=tp_l[x],ans=-1;
			while(l<=r) {
				int mid=(l+r)>>1;
				if(R[x][y]>=stk_l[x][mid]) r=mid-1,ans=stk_l[x][mid];
				else l=mid+1;
			} 
			if(ans!=-1&&(dp){f[x][ans].num+1,f[x][ans].sum-(x+ans)+2*(y+1)}<f[x][y]) {
				f[x][y]=(dp){f[x][ans].num+1,f[x][ans].sum-(x+ans)+2*(y+1)};
			} 
			l=1,r=tp_r[y],ans=-1;
			while(l<=r) {
				int mid=(l+r)>>1;
				if(L[x][y]<=stk_r[y][mid]) r=mid-1,ans=stk_r[y][mid];
				else l=mid+1;
			}
			if(ans!=-1&&(dp){f[ans][y].num+1,f[ans][y].sum+(ans+y)-2*(x-1)}<f[x][y]) {
				f[x][y]=(dp){f[ans][y].num+1,f[ans][y].sum+(ans+y)-2*(x-1)};
			}
			if(f[x][y].num!=inf) ins(x,y);
		}
	}
	ans={inf,inf};
	for(int i=1;i<=n;i++) if(f[i][i]<ans) ans=f[i][i];
	cout<<ans.num<<' '<<ans.sum<<'\n';
	return 0;
}

```

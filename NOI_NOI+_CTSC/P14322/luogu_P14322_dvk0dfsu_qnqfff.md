### 思路

先另 $b_i=\left|b_i-x\right|$，考虑对 $l$ 扫描线，我们可以用单调栈求出若干最大值相同的区间，那么答案显然是用一些完整的段和一个被截断的段的答案组成，实际上我们只需要解决 $O(n)$ 个形如区间有多少个是 $v$ 的倍数的数，这个问题还是可以离线扫描线，开一个桶，每次给 $b_i$ 的因数加即可，有点卡空间。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,X,a[1000010],A[1000010],b[1000010],B[1000010],tmpl[1000010],st[1000010],stW[1000010],top,ans[1000010],Qans[2000010],Tw[1000010],c[1000010],mx[2000010];vector<int>D[1000010];struct Info{int x,y,id;}Q[1000010],Qw[2000010];
void add(int x,int y){for(;x<=n;x+=x&-x) c[x]+=y;}
int ask(int x){int ans=0;for(;x;x-=x&-x) ans+=c[x];return ans;}
signed main(){
	n=read();m=read();X=read();for(int i=1;i<=n;i++) a[i]=read(),A[a[i]]=1;for(int i=1;i<=n;i++) b[i]=abs(read()-X),B[b[i]]=1;
	for(int i=1;i<=1e6;i++) if(A[i]) for(int j=i;j<=1e6;j+=i) if(B[j]) D[j].push_back(i);
	for(int i=1;i<=m;i++) Q[i].x=read();for(int i=1;i<=m;i++) Q[i].y=read(),Q[i].id=i;sort(Q+1,Q+1+m,[&](Info x,Info y){return x.x>y.x;});
	int Qcnt=0;for(int i=n,j=1;i;i--){
		while(top&&a[i]>a[st[top]]) top--;
		mx[++Qcnt]=a[i];Qw[Qcnt]={i-1,top?st[top]-1:n,Qcnt};st[++top]=i;
		for(;j<=m&&Q[j].x>=i;j++) if(Q[j].x==i){
			int l=1,r=top,mid,res=r;
			auto check=[&](int x){return st[x]<=Q[j].y;};
			while(l<=r) check(mid=l+r>>1)?res=mid,r=mid-1:l=mid+1;
			mx[++Qcnt]=a[st[res]];Qw[Qcnt]={st[res]-1,Q[j].y,Qcnt};
		}
	}sort(Qw+1,Qw+1+Qcnt,[&](Info x,Info y){return x.x<y.x;});
	for(int i=1,j=1,cnt=0;i<=n;i++){cnt+=(!b[i]);for(auto j:D[b[i]]) Tw[j]++;for(;j<=Qcnt&&Qw[j].x<=i;j++) if(Qw[j].x==i) Qans[Qw[j].id]-=Tw[mx[Qw[j].id]]+cnt;}
	sort(Qw+1,Qw+1+Qcnt,[&](Info x,Info y){return x.y<y.y;});for(int i=1;i<=1e6;i++) Tw[i]=0;
	for(int i=1,j=1,cnt=0;i<=n;i++){cnt+=(!b[i]);for(auto j:D[b[i]]) Tw[j]++;for(;j<=Qcnt&&Qw[j].y<=i;j++) if(Qw[j].y==i) Qans[Qw[j].id]+=Tw[mx[Qw[j].id]]+cnt;}
	Qcnt=top=0;for(int i=n,j=1;i;i--){
		while(top&&a[i]>a[st[top]]){add(st[top],-stW[top]);top--;}st[++top]=i;stW[top]=Qans[++Qcnt];add(st[top],stW[top]);
		for(;j<=m&&Q[j].x>=i;j++) if(Q[j].x==i){
			int l=1,r=top,mid,res=r;
			auto check=[&](int x){return st[x]<=Q[j].y;};
			while(l<=r) check(mid=l+r>>1)?res=mid,r=mid-1:l=mid+1;
			ans[Q[j].id]=ask(st[res]-1)+Qans[++Qcnt];
		}
	}for(int i=1;i<=m;i++) cout<<ans[i]<<' ';
	return 0;
}
```

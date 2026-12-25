### 思路

考虑分治，设当前分治区间为 $[l,r]$ 区间中点为 $mid$，计算左下角在 $[l,mid]$ 右上角在 $[mid+1,r]$ 的答案。

按 $y$ 从小到大扫描线，对于一个左部点 $(x,y)$ 若存在 $(p,q)$ 满足 $x<p\land y<q$，则这个点显然已经没用了，于是我们可以用一个单调栈维护当前还有用的左部点，当扫到一个右部点时，我们只要找到其左下角第一个右部点 $(p,q)$，显然我们还是可以用单调栈找到，则贡献为 $y>q$ 的有用左部点数量，在左部点单调栈上二分即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin)),p1==p2?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,stA[200010],topA,stB[200010],topB;struct Info{int x,y,op;}a[200010],b[200010];
signed main(){
	n=read();for(int i=1;i<=n;i++) a[i]={read(),read()};sort(a+1,a+1+n,[&](Info x,Info y){return x.x<y.x;});
	int ans=0;function<void(int,int)>solve=[&](int l,int r){
		if(l==r) return ;int mid=(l+r)>>1;solve(l,mid);solve(mid+1,r);
		int i=l,j=mid+1,cnt=0;for(;j<=r;j++){for(;i<=mid&&a[i].y<a[j].y;i++) b[++cnt]={a[i].x,a[i].y,0};b[++cnt]={a[j].x,a[j].y,1};}for(;i<=mid;i++) b[++cnt]={a[i].x,a[i].y,0};
		auto calc=[&](int y){
			int l=1,r=topA,res=topA+1;
			auto check=[&](int x){return b[stA[x]].y>y;};
			while(l<=r) check(mid=l+r>>1)?res=mid,r=mid-1:l=mid+1;return topA-res+1;
		};
		topA=topB=0;for(int i=1;i<=cnt;i++){
			if(!b[i].op){while(topA&&b[stA[topA]].x<b[i].x) topA--;stA[++topA]=i;}
			else{while(topB&&b[stB[topB]].x>b[i].x) topB--;ans+=topB?calc(b[stB[topB]].y):topA;stB[++topB]=i;}
		}for(int i=l;i<=r;i++) a[i]=b[i-l+1];
	};solve(1,n);cout<<ans;
	return 0;
}
```

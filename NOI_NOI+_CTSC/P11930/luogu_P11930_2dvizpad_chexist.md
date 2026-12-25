喜报：$O(n\sqrt{n\log n})$ 过了。

以下视 $n,m,z$ 同阶。

看到这道题的 25s 超大时限，怎么能忍住不打暴力呢？所以我先打了个 $O(n^2)$ 的暴力，期望得分 $10$ 分，实际得分 $50$ 分。

:::info[暴力]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+3;
int n,m,z,op,x,y;
long long a[N],v[N],s;
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>z;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=m+z;i++){
		cin>>op>>x>>y;
		if(op==1)for(int j=1;j<=x;j++)v[j]+=y;
		else{
			s=0;
			for(int j=1;j<=x;j++)s+=(a[j]>=y)*v[j];
			cout<<s<<'\n';
		}
	}
}
```
:::

然后，不难想到分块，块内按 $a_i$ 排序，每次查询二分即可，复杂度平衡一下可得 $O(n\sqrt{n\log n})$，期望得分 $50$ 分，实际得分 $90$ 分，调整块长后得分 $100$ 分。

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e6+3,M=1e4;
int n,m,z,a[N],p[N],len,bl,l[M],op,x,y,L[M],R[M];
ll v[N],s[M][M],tg[M];
struct node{
	int x,i;
}b[M][M];
bool cmp(node a,node b){return a.x>b.x;}
void add(int x,int y){
	for(int i=1;i<p[x];i++)tg[i]+=y;
	for(int i=L[p[x]];i<=x;i++)v[i]+=y;
	for(int i=1;i<=l[p[x]];i++)s[p[x]][i]=s[p[x]][i-1]+v[b[p[x]][i].i];
}
ll ask(int x,int y){
	ll ans=0;
	for(int i=1;i<p[x];i++){
		int r=l[i],l=0;
		while(l<r){
			int mid=(l+r+1)/2;
			if(b[i][mid].x>=y)l=mid;
			else r=mid-1;
		}
		ans+=tg[i]*l+s[i][l];
	}
	for(int i=L[p[x]];i<=x;i++)ans+=(a[i]>=y)*(tg[p[x]]+v[i]);
	return ans;
}
int rd(){
	char c;
	while(!isdigit(c=getchar_unlocked()));
	int x=c-'0';
	while(isdigit(c=getchar_unlocked()))x=x*10+c-'0';
	return x;
}
int main(){
	n=rd(),m=rd(),z=rd(),len=sqrt(n*log2(n)+1)*2,bl=(n-1)/len+1;
	for(int i=1;i<=n;i++)a[i]=rd(),p[i]=(i-1)/len+1;
	for(int i=1;i<=bl;i++){
		L[i]=R[i-1]+1,R[i]=min(i*len,n),l[i]=R[i]-L[i]+1;
		for(int j=1;j<=l[i];j++)b[i][j]={a[L[i]+j-1],L[i]+j-1};
		sort(b[i]+1,b[i]+l[i]+1,cmp);
	}
	while(m+z--){
		op=rd(),x=rd(),y=rd();
		if(op==1)add(x,y);
		else cout<<ask(x,y)<<'\n';
	}
}
```
:::

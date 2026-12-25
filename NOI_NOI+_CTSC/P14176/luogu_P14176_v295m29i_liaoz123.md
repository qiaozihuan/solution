行、列染色问题，套路地记录每行、每列最后一次修改的颜色与时间。通过这两个信息我们可以获知每个点的具体情况。

考察一个 $k\times k$ 子矩阵的合法性，有两种情况：  
$\bullet$ 矩阵涉及到的行、列最后一次修改都是红色。  
$\bullet$ 矩阵涉及到的列最后一次修改都是红色，涉及到的行存在白色，但是其修改时间要早于列的红色修改的最早时间。行、列交换同理。

第一种情况显然全部都是红色，第二种情况之前染上的白色被之后染上的红色覆盖了。

我们对于 $[1,n-k+1]$ 的每个 $i$，如果当前 $[i,i+k-1]$ 都是红色修改，则我们设 $type_i=1$，并求出 $[i,i+k-1]$ 中的最早修改时间。若存在白色修改，则设 $type_i=0$，并求出区间中最晚的白色修改时间。

我们维护四棵权值树状数组，分别维护：  
$\bullet$ 所有 $type=1$ 的列中有多少个最早红色修改时间为 $i$ 的列。  
$\bullet$ 所有 $type=0$ 的列中有多少个最晚白色修改时间为 $i$ 的列。  
$\bullet$ 所有 $type=1$ 的行中有多少个最早红色修改时间为 $i$ 的行。  
$\bullet$ 所有 $type=0$ 的行中有多少个最晚白色修改时间为 $i$ 的行。

第一种的情况的贡献是好计算的，第二种情况只需要根据限制，到对应树状数组上查找对应的区间即可。

修改只会改变至多 $k$ 个行或列的 $type$ 及其权值，每次修改删去原有贡献，加上新贡献即可。复杂度 $O(nk^2+nk\log n)$

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5;
ll ans;
int a[N],b[N],ta[N],tb[N],n,k;
struct BIT{
	int t[N];
	void insert(int x,int y){
		x++;
		for(int i=x;i<=n+1;i+=(i&(-i)))
		t[i]+=y;
	}
	int sum(int x){
		int ss=0;x++;
		for(int i=x;i;i-=(i&(-i)))
		ss+=t[i];return ss;
	}
}ar,aw,br,bw;
int querya(int x){
	int ty=1,ma=-1,mi=1e9;
	for(int i=x;i<=x+k-1;i++){
		if(a[i]==1)mi=min(mi,ta[i]);
		else ma=max(ma,ta[i]),ty=0;
	}
	if(ty==1)return br.sum(n)+bw.sum(mi);
	else return br.sum(n)-br.sum(ma);
}
int queryb(int x){
	int ty=1,ma=-1,mi=1e9;
	for(int i=x;i<=x+k-1;i++){
		if(b[i]==1)mi=min(mi,tb[i]);
		else ma=max(ma,tb[i]),ty=0;
	}
	if(ty==1)return ar.sum(n)+aw.sum(mi);
	else return ar.sum(n)-ar.sum(ma);
}
void changea(int x,int op){
	int ty=1,ma=-1,mi=1e9;
	for(int i=x;i<=x+k-1;i++){
		if(a[i]==1)mi=min(mi,ta[i]);
		else ma=max(ma,ta[i]),ty=0;
	}
	if(ty==1)ar.insert(mi,op);
	else aw.insert(ma,op);
}
void changeb(int x,int op){
	int ty=1,ma=-1,mi=1e9;
	for(int i=x;i<=x+k-1;i++){
		if(b[i]==1)mi=min(mi,tb[i]);
		else ma=max(ma,tb[i]),ty=0;
	}
	if(ty==1)br.insert(mi,op);
	else bw.insert(ma,op);
}
int main(){
	cin>>n>>k;ans=1ll*(n-k+1)*(n-k+1);
	for(int i=1;i<=n;i++)
	a[i]=b[i]=1,ta[i]=tb[i]=0;
	ar.insert(0,n-k+1);br.insert(0,n-k+1);
	for(int i=1;i<=n;i++){
		int c,op,x;scanf("%d%d%d",&c,&op,&x);
		for(int j=max(x-k+1,1);j+k-1<=n&&j<=x;j++)
		if(op==0)ans-=querya(j),changea(j,-1);else ans-=queryb(j),changeb(j,-1);
		if(op==0)a[x]=c,ta[x]=i;else b[x]=c,tb[x]=i;
		for(int j=max(x-k+1,1);j+k-1<=n&&j<=x;j++)
		if(op==0)ans+=querya(j),changea(j,1);else ans+=queryb(j),changeb(j,1);
		printf("%lld\n",ans);
	}
	return 0;
}
```

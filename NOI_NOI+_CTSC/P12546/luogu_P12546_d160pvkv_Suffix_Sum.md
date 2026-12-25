模拟赛考了这题，场上写挂了，赛后调了一会就过了，且与其他写法感觉有一些区别，故写一篇题解。

首先将 $a_1,...,a_n$ 从小到大排序，需要将每个 $a_i$ 分在总共两组里。

#define $chk(i,j,k)$ 检查 $a_i,a_j,a_k$ 在一组中相邻是否合法

我们考虑整个决策过程，是先决策一位的分组，然后会有很多已经由限制得出的无决策分组，然后再找到一位有决策分组再进行决策。

以下的限制 $(i,j)$ 代表还存在一个 $k(k>j)$ 使得 $chk(i,j,k)$ 非法；如果无限制，那么就代表不存在这样的 $k$ 使得 $chk(i,j,k)$ 非法，此时就不需要记录 $i$ ，只需要记录 $j$。

具体地来说，不妨设我们当前两组结尾为 $j1,j2$，并且这两组对后一位无限制，我们决策 $i$ 到底在哪一组里面，不妨设是 $j1$ 和 $i$ 在一组，那么我们可以lower_bound地找到第一组可以接在这组后面的第一个数 $go$，代表在 $go$ 以及之后的数都可以接在 $i$ 之后，而在 $go$ 之前的数都不可以接在 $i$ 之后。同时这意味着 $[i+1,go-1]$ 这个区间之间的所有数都得接在 $j2$ 之后，需要 $chk(j2,i+1,i+2),chk(i+1,i+2,i+3),...chk(lst3,lst2,lst1)$。


这些 chk 都是可以快速处理的，若有一组非法，那么说明这个方案直接非法，直接不转移。当前的结尾分别从 $j1,j2$ 变为了 $j1,lst1$，如果有 $chk(lst2,lst1,go)$ 的话就说明对于 $lst1$ 这一结尾没有任何限制，对于 $j1,lst1$ 都没有任何限制，那么就可以转移到新的状态了；如果 $chk(lst2,lst1,go) $ 非法，那么 $go$ 必须和 $j1$ 连，这样又可以同上述过程求出新的 $go$，并且再进行递归。注意可能需要特判处理一些边界情况。

发现当决策 $i$ 时必有一组结尾为 $i-1$，并且我们肯定希望另一组的结尾越大越好，这样留给后面空间更优，那么我们记 $f0_i$ 代表当决策第 $i$ 个点时，两结尾无任何限制，其中一个结尾为 $i-1$，另一个结尾最大为 $f0_i$。那么这样我们就有一个 $O(n^2logn)$ 复杂度的算法。~~由于继续递归的条件十分苛刻，说不定可以直接冲过去（未实现）~~

那么我们希望将这个不停找 $go$ 的过程也用 $dp$。

我们先想无限制的转移，我们先判定其他已经已知的合法性，如果 $chk(lst2,lst1,go)$ 合法，那么就说明对后面无任何限制，可以直接转移到 $f0_{go}$。

如果 $chk(lst2,lst1,go)$ 不合法，那么我们会发现主要问题是我们要记录两个状态，分别为 $go$ 必连的一个点，和 $(lst2,lst1)$ 这一个限制。但是我们发现一个神奇的性质。$go-2$ 必连 $go$ 与 限制为 $(go-2,go-1)$ 必满足之一，于是我们记 $f1_i$ 为当前枚举到了 $i$ 并且 $i-2$ 必连 $i$ 的情况下，限制 $(lst2,lst1)$ 中的 $lst2$ 最大是多少(此时的 $lst1=i-1$)。记 $f2_i$ 为当前枚举到了 $i$ 并且限制为 $(i-2,i-1)$，$i$ 必连的点 $k$ 中最大的一个。

有限制的转移的讨论其实是类似的，区别在于还需要判掉之前限制组成的 $chk$ 非法的情况，总复杂度 $O(nlogn)$，具体讨论较为繁琐但思路较为清晰，感觉确实讲的有点抽象不过已经尽力了，可以直接看看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+5;
int T,n;
int a[N];
int f[N][3];//0:不强制 1:强制i-2连i, 2:强制f连i 
int qzh[N];
inline bool qry(int l,int r){//判在(l,r)之间的chk(l,l+1,l+2),chk(l+1,l+2,l+3)...chk(r-2,r-1,r) 
	if(r-l+1<=2)return true;
	return (qzh[r-2]-qzh[l-1]==r-l-1);
}
inline bool chk(int l,int mid,int r){
	return a[l]+a[r]-2*a[mid]>=0;
}
void solve1(int j1,int j2,int i){//无限制转移当前j1和i连。 
	if(j1<=0||j2<=0)return;
	int go=lower_bound(a+1,a+n+1,2*a[i]-a[j1])-a;
	go=max(go,i+1);
	if(go==i+1)f[i+1][0]=max(f[i+1][0],j2);//当go=i+1时，两限制都可以随便取。 
	else if(qry(i+1,go-1)){
		if(go==i+2||chk(j2,i+1,i+2)){
			int lst=go-2;
			if(go==i+2)lst=j2;
			if(chk(lst,go-1,go))f[go][0]=max(f[go][0],i);//满足条件，后面无限制 
			else if(go==i+2)f[go][1]=max(f[go][1],j2);//当前强制go和go-2连，限制为j2和go-1 
			else f[go][2]=max(f[go][2],i);//当前限制肯定为(go-2,go-1)，强制i和go连 
		}
	}
}
void solve2(int j1,int j2,int i){//有限制转移，当前j2和 i-1 有限制， j1和 
	if(j1<=0||j2<=0)return;
	int go=lower_bound(a+1,a+n+1,2*a[i-1]-a[j2])-a;
	//不会出现go=(i-1)+1的情况 
	if(qry(i,go-1)){
		if(go==i+1||chk(j1,i,i+1)){
			int lst=go-2;
			if(go==i+1)lst=j1;
			if(chk(lst,go-1,go))f[go][0]=max(f[go][0],i-1);//满足条件，后面无限制 
			else if(go==i+1)f[go][1]=max(f[go][1],j1);//当前强制go和go-2连，限制为j1和go-1 
			else f[go][2]=max(f[go][2],i-1);//当前限制肯定为(go-2,go-1)，强制i-1和go连 
		}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>T;
	memset(f,~0x3f,sizeof(f));
	while(T--){
		cin>>n;
		for(int i=1;i<=n;i++)cin>>a[i];
		sort(a+1,a+n+1);
		a[n+1]=2e9;n++;
		for(int i=1;i<n-1;i++)if(chk(i,i+1,i+2))qzh[i]++;
		for(int i=1;i<n-1;i++)qzh[i]+=qzh[i-1];
		f[2][0]=1;
		for(int i=2;i<n;i++){
			solve1(f[i][0],i-1,i);
			solve1(i-1,f[i][0],i);
			solve2(i-2,f[i][1],i);
			solve2(f[i][2],i-2,i);
		}
		if(max(max(f[n][0],f[n][1]),f[n][2])>0)cout<<"YES"<<'\n';
		else cout<<"NO"<<'\n';
		for(int i=0;i<=n;i++)qzh[i]=0,a[i]=0,f[i][0]=f[i][1]=f[i][2]=-0x3f3f3f3f;
	}
	return 0;
}
```

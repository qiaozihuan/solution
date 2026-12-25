提供一个分块在线做法，另一篇一样的题解给挂了链接貌似没多少人看的亚子。

双倍经验 [CF765F](https://www.luogu.com.cn/problem/CF765F)。

### 题目大意

给定一个长度为 $n$ 的序列，$m$ 次求 $[l,r]$ 区间内数值上差的绝对值的最小值，且要求这两个数不相等。

$1\leq n,m \leq 10^5$，值域 $[1,10^9]$，数据随机。

### 题目解析

考虑分块会把答案分成哪些情况，我们将点对按照左右端点所在位置分类。

第一种情况，左右端点都在整块内，我们设 $s_{l,r}$ 表示从第 $l$ 块到第 $r$ 块的答案。

第二种情况，左端点在左散块，右端点在整块，我们设 $f_{l,r}$ 表示左端点在 $l$ 到 $l$ 所在块右端点这个区间，右端点在 $l$ 所在块的下一个块到 $r$ 块之间的答案。

第三种情况，左端点在整块，右端点在右散块，我们设 $g_{r,l}$ 和 $f$ 同理。

不难发现 $f,g$ 的范围完全不交，可以合并成一个 $f$ 数组，这个优化在双倍经验题里无用，在本题可以优化空间。

第四种情况，两端点都在散块。

考虑第一种情况，假设 $val(i,j)$ 表示左端点在 $i$ 块，右端点在 $j$ 块的所有答案。

那么就可以类似区间 dp 的做法，将 $s$，求出来，具体的 $s_{l,r} = \min(s_{l,r-1},s_{l+1,r},val(l,r))$。

$s_{i,i}$ 的初值可以暴力求出来，表示左右端点都在第 $i$ 块内。

如何处理 $val$ 呢？我们先将块内排序，然后将两个块归并起来即可。

同理归并可以处理上述的第四种情况。

如何处理 $f$，考虑枚举当前块，向对应的方向推，每次将新块和当前块归并起来，在对应位置记下贡献，做一遍前缀最小值即可。

查询区间，只需要利用上述数组就能 $O(\sqrt{n})$ 求出来答案。

这些部分的预处理复杂度都是 $O(n\sqrt{n})$，所以总复杂度 $O((n+m)\sqrt{n})$。

### Code

```cpp
#include <iostream>
#include <algorithm>
#include <cstdio>
#include <cstring>
#include <cmath>
#include <queue>
using namespace std;
int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int N = 1e5+5;
const int SN = 350;
int a[N],n,m,inf = 1e9;
struct aa{
	int id,val;
	bool operator<(const aa&x)const{
		if(val==x.val){
			return id<x.id;
		}else{
			return val<x.val;
		}
	}
}b[N]; 
int bel[N],L[N],R[N];
int val(int l,int r,int ll,int rr){//表示将[l,r]和[L,R]归并 
	int x = bel[l],y = bel[ll];
	int pre = 0;
	int siz = R[x]-L[x]+1+R[y]-L[y]+1;
	int ans = 1e9;
	int f1=L[x],f2=L[y];
	for(int i=1;i<=siz;i++){
		int now;
		if(f1>R[x]){
			now = b[f2].id;
			f2++;
		}else if(f2>R[y]){
			now = b[f1].id;
			f1++;
		}else{
			if(b[f1].val<b[f2].val){
				now = b[f1].id;
				f1++;
			}else{
				now = b[f2].id;
				f2++;
			}
		}
		if((now<=rr&&now>=ll)||(now>=l&&now<=r)){
			if(!pre){
				pre = now;
			}else{
				if(a[pre]!=a[now]){
					ans = min(ans,abs(a[pre]-a[now]));
				}
				
				pre = now;
			}
		}
	}
	
	
	return ans;
} 
int f[SN][N],s[SN][SN];
int main(){
	n = read();m = read();
	for(int i=1;i<=n;i++){
		a[i] = read();
		b[i].id = i;b[i].val = a[i];
	}
	int siz = sqrt(n);
	for(int i=1;i<=n;i++){
		bel[i] = (i-1)/siz+1;
		if(!L[bel[i]]){
			L[bel[i]] = i;
		}
		R[bel[i]] = i;
	}
	memset(f,0x3f,sizeof(f));
	memset(s,0x3f,sizeof(s));
	for(int i=1;i<=bel[n];i++){
		sort(b+L[i],b+R[i]+1);
		for(int j=i-1;j>=1;j--){
			int l=L[j];
			for(int k=L[i];k<=R[i];k++){
				while(l<R[j]&&b[l].val<b[k].val){
					l++;
				}
				int u = b[k].id;
				if(l==L[j]){
					f[j][u] = min({f[j][u],b[l].val==b[k].val?inf:abs(b[l].val-b[k].val)}); 
				}else {
					f[j][u] = min({f[j][u],b[l].val==b[k].val?inf:abs(b[l].val-b[k].val),b[k].val==b[l-1].val?inf:abs(b[k].val-b[l-1].val)});
				}
			}
			f[j][L[i]] = min({f[j+1][L[i]],f[j][L[i]]});
			for(int k=L[i]+1;k<=R[i];k++){
				f[j][k] = min({f[j+1][k],f[j][k-1],f[j][k]});
			}
		}
	}
	for(int i=bel[n];i>=1;i--){
		for(int j=i+1;j<=bel[n];j++){
			int l=L[j];
			for(int k=L[i];k<=R[i];k++){
				while(l<R[j]&&b[l].val<b[k].val){
					l++;
				}
				int u = b[k].id;
				if(l==L[j]){
					f[j][u] = min({f[j][u],b[l].val==b[k].val?inf:abs(b[l].val-b[k].val)}); 
				}else {
					f[j][u] = min({f[j][u],b[l].val==b[k].val?inf:abs(b[l].val-b[k].val),b[k].val==b[l-1].val?inf:abs(b[k].val-b[l-1].val)});
				}
			}
			f[j][R[i]] = min({f[j-1][R[i]],f[j][R[i]]});
			for(int k=R[i]-1;k>=L[i];k--){
				f[j][k] = min({f[j-1][k],f[j][k+1],f[j][k]});
			}
		}
	}
	for(int i=1;i<=bel[n];i++){
		for(int j=L[i];j<R[i];j++){
			s[i][i] = min(s[i][i],b[j+1].val==b[j].val?inf:b[j+1].val-b[j].val);
//			cout<<"S:"<<j<<" "<<b[j+1].val<<" "<<b[j].val<<"\n";
		}
//		cout<<"S:"<<s[i][i]<<"\n";
	}
	for(int i=2;i<=bel[n];i++){
		for(int l=1;l+i-1<=bel[n];l++){
			int r = l+i-1;
			s[l][r] = min({s[l+1][r],s[l][r-1],val(L[l],R[l],L[r],R[r])});
		}
	}
	while(m--){
		int l,r,ans = 1e9;
		l = read();r = read();
		if(bel[l]==bel[r]){
			int pre = 0;
			for(int i=L[bel[l]];i<=R[bel[l]];i++){
				if(b[i].id>=l&&b[i].id<=r){
					if(!pre){
						pre = i;
					}else{
						if(b[pre].val!=b[i].val){
							ans = min(ans,abs(b[pre].val-b[i].val));
						}
						pre = i;
					}
				}
			}
		}else{
			ans = min({f[bel[l]+1][r],f[bel[r]-1][l],s[bel[l]+1][bel[r]-1]});
			ans = min(ans,val(l,R[bel[l]],L[bel[r]],r));
		}
		cout<<ans<<"\n";
	}
	return 0;
}
/*
8
3 1 4 1 5 9 2 6
1
1 3
*/
```

## 解法

可以发现这个限制就相当于对于所有 $a_i>0$ 的 $i$，区间 $[1,a_i]$ 和 $[i-a_i+1,i]$ 完全相同。  
可以发现这其实就是 [P3295](https://www.luogu.com.cn/problem/P3295)，双倍经验。  
首先暴力做法就是扫一遍区间，把对应点加入并查集中，这样是 $O(n^2\alpha(n))$ 的，考虑优化。  
由于并查集的并操作具有可合并性，所以我们可以考虑上倍增加速。  
具体而言，我们把一个点拆成 $\log n$ 个点，分别代表从点 $i$ 开始，长为 $2^k$ 的区间。  
那么我们处理限制的时候，对区间做二进制拆分，会拆成 $\log n$ 个区间，分别执行并查集的并操作即可。  
这样还没完，由于我们最终只会查询长度为 $1$ 的区间，所以我们还需要下放关系。  
也就是我们从最长的区间开始枚举，查找它的祖先，把它和它的祖先都分成两半，分别合并两者的前半部分和后半部分。  
这样最终我们就知道了哪些点是相同的，时间复杂度 $O(n\log n)$（忽略并查集）。  
至于要求序列的字典序最小，看看代码就知道了。  

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define per(i,a,b) for(int i=(a);i<=(b);i++)
#define rep(i,b,a) for(int i=(b);i>=(a);i--)
#define all(x,l,r) &(x)[l],&(x)[r]+1
#define bit(x) (1ll<<(x))
const int N=2e5+5;
int n,a[N];
int tot,ans[N];
int lg[N],fa[30][N];
void init(){
    per(i,2,n) lg[i]=lg[i>>1]+1;
    per(i,0,lg[n]) iota(all(fa[i],1,n),1);
}
int find(int k,int x){
	return fa[k][x]==x?x:fa[k][x]=find(k,fa[k][x]); 
}
void merge(int k,int x,int y){
	x=find(k,x);y=find(k,y);
	if(x!=y) fa[k][x]=y;
}
void update(int l1,int r1,int l2,int r2){
    if(l1==l2) return;
    rep(k,lg[n],0) if(l1+bit(k)-1<=r1){
        merge(k,l1,l2);
        l1+=bit(k);
        l2+=bit(k);
    }
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;init();
    per(i,1,n) cin>>a[i];
    per(i,1,n) if(a[i])
        update(1,a[i],i-a[i]+1,i);
    rep(i,lg[n],1) per(j,1,n-bit(i)+1){
		int p=find(i,j);
		merge(i-1,j,p);
		merge(i-1,j+bit(i-1),p+bit(i-1));
	}
	per(i,1,n) if(!ans[find(0,i)])
		ans[find(0,i)]=++tot;
	per(i,1,n) cout<<ans[find(0,i)]<<" \n"[i==n];
	return 0;
}
```

### 前置知识
对于这题，我们要知道一个扩展概念：

**广义笛卡尔树**  
广义笛卡尔树中有两种点：
* 圆点：代表原数组中的单个元素。
* 方点：代表一个区间。

建树过程：
* 根节点是一个代表整个区间的方点。
* 对于每个方点，找出区间内的所有最大值，将它们作为圆点挂载为子节点。
* 这些圆点会将原区间分割成多个子区间，再将每个子区间作为新的方点挂载为子节点。
* 递归进行建树。

### 分析
对于这题，我们先转换一下，令 $b_i=\max(a_i,a_{i+1})$。

那么合并 $a_i,a_{i+1}$ 的操作就等同于把 $b_i$ 删掉，并将
$$
b_{i-1}\gets \max(b_{i-1},b_i+1)\\
b_{i+1}\gets \max(b_{i+1},b_i+1)
$$

这样我们就可以在 $b$ 数组上进行贪心的合并：每次选择最小的 $b_i$，将它进行合并操作。

还有一条我们需要用到的性质：  
一个长度为 $k$ 的连续段，所有元素为 $B$，那么进行合并操作，可以变为一个长度为 $\left\lfloor \frac{k}{2} \right\rfloor$ 的连续段，所有元素为 $B+1$。

---

对于一个询问 $[l,r]$，我们找到该区间的最大值 $mx$，并找到该区间最大值的最左下标 $L$，和最右下标 $R$，那么询问可以被拆分为：
* 区间 $[L,R]$ 全部合并成 $mx$ 的个数，发现这个区间是广义笛卡尔树上的一部分。
* 区间 $[l,L)$ 全部合并成 $mx$ 的个数，发现这个区间是以 $[1,L)$ 建出的广义笛卡尔树上的一部分。
* 区间 $(l,R]$ 全部合并成 $mx$ 的个数，同理，是以 $(R,n)$ 建出的一部分。

我们求出来之后上述，根据刚刚的性质，求答案就很轻松了。

---

我们对**方点**设 $dp_i$ 表示将该方点代表的区间全部合并为区间最大值，最大值的个数。  

对于 $[L,R]$ 的我们对整体建出广义笛卡尔树维护上述 dp 后，使用差分获得最终答案，实际求前缀和可以和下面算法一起做。

对于 $[1,L)$ 和 $(R,n]$ 是类似的，这里以 $[1,L)$ 为例子。  

因为笛卡尔树建树是使用栈，一个一个点加入的。  

于是我们从左往右扫一遍，维护栈（即根节点到最右节点的链）里的元素的 dp 值。

加入一个点时就不断往上更新祖先的 dp 值，如果发现祖先的 dp 值未被改变就立即退出，这样就保证了这部分是线性的。

但处理询问是要带 $\log$ 的，因为离线成 $[l,L)$ 或 $(R,n]$ 时，需要二分找到代表该区间的节点。

时间复杂度为 $O(n\log n)$。
:::success[code]
```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lg(x) (31-__builtin_clz(x)) 
typedef long long ll;
using namespace std;
const int N=3e5+100;
int n,q;
int a[N],b[N];
int mx[N],ans[N];
int ST[N],top;
int dp[N];
int l[N],r[N];
int pre[N];
struct node{
	int mx,L,R;
};
node st[N][22];
vector<int> ql[N],qr[N];
node Max(node &x,node &y){
	if(x.mx>y.mx) return x;
	if(y.mx>x.mx) return y;
	return {x.mx,x.L,y.R};
}
node merge(int l,int r){
	int s=lg(r-l+1);
	return Max(st[l][s],st[r-(1<<s)+1][s]);
}
int bc(int s,int x,int y){
	if(y-x>30) return 0;
	return s>>(y-x);
}
void solve(vector<int> Q[N],bool is){
	top=0;
	#define Top ST[top]
	#define Now ST[now]
	for(int i=1;i<n;i++){
		bool ok=false;
		while(top&&b[Top]<b[i]) ok=true,top--;
		int lnum=0,ldp=0;
		if(top&&b[Top]==b[i]){
			lnum=b[i],ldp=dp[top];
			dp[top]++;
		}else{
			if(ok) lnum=b[ST[top+1]],ldp=dp[top+1];
			if(ok) dp[top+1]=1+bc(dp[top+1],b[ST[top+1]],b[i]);
			else dp[top+1]=1;
			ST[++top]=i;
		}
		int now=top-1;
		while(now){
			int ndp=dp[now]-bc(ldp,lnum,b[Now])+bc(dp[now+1],b[ST[now+1]],b[Now]);
			if(ndp==dp[now]) break;
			ldp=dp[now];
			lnum=b[Now];
			dp[now]=ndp;
			now--;
		}
		for(auto it:Q[i]){
			int l=0,r=top+1;
			while(l+1<r){
				int mid=(l+r)>>1;
				if(b[ST[mid]]<mx[it]) r=mid;
				else l=mid;
			}
			if(r<=top) ans[it]+=bc(dp[r],b[ST[r]],mx[it]);
		}
		if(is) pre[i]=dp[top];
	}
	#undef Top
	#undef Now
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<n;i++) b[i]=max(a[i],a[i+1]);
	for(int i=1;i<n;i++) st[i][0]={b[i],i,i};
	for(int s=1;n>>s;s++)
		for(int i=1;i+(1<<s)-1<n;i++)
			st[i][s]=Max(st[i][s-1],st[i+(1<<(s-1))][s-1]);
	for(int i=1;i<=q;i++){
		cin>>l[i]>>r[i];
		if(l[i]==r[i]) mx[i]=a[l[i]],ans[i]=-1;
		else{
			r[i]--;
			node tmp=merge(l[i],r[i]);
			mx[i]=tmp.mx;
			ql[r[i]].push_back(i);
			qr[n-l[i]].push_back(i); 
		}
	}
	solve(ql,1);
	reverse(b+1,b+n);
	solve(qr,0);
	reverse(b+1,b+n);
	for(int i=1;i<=q;i++){
		if(ans[i]==-1) continue;
		node tmp=merge(l[i],r[i]);
		ans[i]+=pre[tmp.R]-pre[tmp.L]+1;
		mx[i]=mx[i]+lg(ans[i])+1;
	}
	for(int i=1;i<=q;i++) cout<<mx[i]<<"\n"; 
	return 0;
}

```
:::

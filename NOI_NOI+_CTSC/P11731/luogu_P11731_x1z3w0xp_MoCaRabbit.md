这题比较简单啊，首先对于这种区间修改问题，我们可以考虑维护原序列的差分数组 $d_i=a_i\bigoplus a_{i-1}$。

然后第一个操作就是线性基的插入和删除了。

第二个操作是线性基把一个区间的数从线性基里删除，并把区间中间全部赋值为 $0$，区间头尾还需要一次插入删除。

第三个操作就是线性基的正常操作。

现在我们有两个问题，第一个问题，就是如何处理线性基区间赋值为 $0$。

这个每次在线性基里删除几次就可以删掉几个数，而插入的数的个数是 $O(n+q)$ 的，所以删除操作次数也是 $O(n+q)$ 的，所以区间修改操作其实就是包装了一下的单点修改操作。

这里因为这道题目时间瓶颈在线性基的操作，所以其实我们可以暴力扫这个区间，有修改再去修改。

那现在最难办的问题就是线性基如何删除了。

lxl 在 SC 省集曾说过：任何插入删除问题都可以多个 $\log$ 转成插入撤销问题。

说简单一点就是套一个线段树分治就可以处理，线性基的撤销可以直接维护上一次修改了什么来做。

使用 STL 的 `bitset`，设 $n$ 和 $q$ 同阶，此时的时间复杂度就是 $O(\dfrac{n^3\log n}{w})$。

有点难以通过此题，但应该卡卡是可以过的。

那我们可以尝试直接去改装我们的线性基了。

可以记录一下删除时间，我们尽量保留删除时间晚的，每次查询只使用删除时间大于当前时间的数就行了。

难道每次插入的时候找到一个位置，这个地方原有的数的删除时间比这个数早，难道就可以把他踢出去了吗？

显然是不能的。

但我们可以将新数放到这个位置，将原有的数异或上新数之后再去低位插入，这样就没问题了。

这个方法可以理解为按照删除时间倒序插入，先插入的保留在线性基里面最优。

那个被踢出去的原有的数就是在高位都遇到了比它更优的了（按删除时间倒序插入来理解就是高位的都插不进去），所以可以继续遍历低位去插入了。

处理删除时间和修改的一些信息，可以先暴力的 $O(nq)$ 把修改都处理出来就行了。

然后这道题 $O(\dfrac{n^3}{w})$ 就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k,m,opt[2010],l[2010],r[2010],POS[2010];
bitset<2010>a[2010],b[2010],w[2010],A[2010],val[2010];
int id[2010];
vector<int>pos[2010],t[2010];
vector<bitset<2010> >upd[2010];
inline void insert(bitset<2010>x,int t){
	for(int p=k-1;p>=0;p--){
		if(!x[p]) continue;
		if(b[p].none()){b[p]=x,id[p]=t;return;}
		if(id[p]<t) swap(x,b[p]),swap(id[p],t);
		x^=b[p];
	}
}
inline bitset<2010> ask(int t){
	bitset<2010>ans;
	for(int p=k-1;p>=0;p--) if(!ans[p] && b[p].any() && id[p]>t) ans^=b[p];
	return ans;
}
inline void print(bitset<2010>x){for(int i=k-1;i>=0;i--) cout<<x[i];}
signed main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>k>>m;
	for(int i=1;i<=n;i++) cin>>a[i],val[i]=a[i]^a[i-1];
	for(int i=1;i<=m;i++){
		cin>>opt[i];
		if(opt[i]==1){
			cin>>l[i]>>r[i]>>w[i];
			for(int j=l[i];j<=r[i];j++) a[j]^=w[i];
			pos[POS[l[i]]].push_back(l[i]),t[POS[l[i]]].push_back(i);
			pos[POS[r[i]+1]].push_back(r[i]+1),t[POS[r[i]+1]].push_back(i);
			upd[POS[r[i]+1]].push_back(val[r[i]+1]),upd[POS[l[i]]].push_back(val[l[i]]);
			val[r[i]+1]=a[r[i]+1]^a[r[i]],val[l[i]]=a[l[i]]^a[l[i]-1];
			POS[l[i]]=POS[r[i]+1]=i;
		}
		if(opt[i]==2){
			cin>>l[i]>>r[i]>>w[i];
			bitset<2010>q,b;
			for(int j=l[i]-1;j<=r[i]+1;j++) A[j]=a[j];
			for(int j=l[i];j<=r[i];j++) a[j]=w[i];
			for(int j=l[i];j<=r[i]+1;j++){
				q=A[j]^A[j-1],b=a[j]^a[j-1];
				if(q!=b) pos[POS[j]].push_back(j),t[POS[j]].push_back(i),upd[POS[j]].push_back(val[j]),val[j]=b,POS[j]=i;
			}
		}
	}
	for(int i=1;i<=n;i++) pos[POS[i]].push_back(i),t[POS[i]].push_back(m+1),upd[POS[i]].push_back(a[i]^a[i-1]);
	for(int j=0;j<pos[0].size();j++) insert(upd[0][j],t[0][j]);
	for(int i=1;i<=m;i++){
		if(opt[i]==1){
			for(int j=0;j<pos[i].size();j++) insert(upd[i][j],t[i][j]);
		}
		if(opt[i]==2){
			for(int j=0;j<pos[i].size();j++) insert(upd[i][j],t[i][j]);
		}
		if(opt[i]==3) print(ask(i)),cout<<"\n";
	}
    return 0;
}
```

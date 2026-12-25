我们带来一个无随机做法，可以做到 10.977179。

如果加上玄学随机扰动，可以做到 10.655250。

---

**请仔细注意下标。**

**能求区间第 $k$ 大，也就能求第区间 $k$ 小。下面提到区间第 $k$ 小是正常现象。**

假如说我们现在想确定位置 $i$，并且知道了 $p_{1 \sim i}$ 有哪些数。那么也就能知道 $p_{(i+1) \sim n}$ 有哪些数了。

我们每次都询问 $(i,n,*)$，来尝试找到 $p_i$。

接下来让 $p_{1\sim(i-1)}$ 是橙色元素，$p_i$ 是橙蓝色元素，$p_{(i+1)\sim n}$ 是灰色元素。那么我们把 $1 \sim n$ 所有数字写成一排。

![](https://cdn.luogu.com.cn/upload/image_hosting/a8h72vkz.png)

所以说花费代价大约是 $\dfrac{\log(i)}{n-i+1}$。

另外，如果你把排列反过来，也就是说你得知了 $p_{1 \sim (i-1)}$ 有哪些数和 $p_{i \sim n}$ 有哪些数，你能用 $\dfrac{\log(n-i+1)}{i}$ 的代价得知 $p_i$。

---

等等！你怎么能确定 $p_{1 \sim i}$ 或者 $p_{1 \sim i-1}$ 有哪些数字呢？

接下来令 $A = \lfloor\dfrac{n}{2}\rfloor$。

使用这样的顺序来确定数字：

先花费 $1$ 的代价确定 $p_{(A+1) \sim n}$ 的集合。然后使用第一种方法求出来 $p_{A},p_{A-1},p_{A-2},...,p_1$，然后使用第二种方法求出来 $p_{A+1},p_{A+2},...,p_n$。不难发现这样就是正确的。

来仔细分析一下次数吧！

仔细分析一共有 $q$ 个橙色元素的时候，需要多少次询问。简单 dp 即可。

```cpp
#include <bits/stdc++.h>
#define int long long
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define TIAO cout << fixed << setprecision(15)
using namespace std;
/*
by qqqaaazzz
*/
int f[500010];

signed main()
{
	int n;
	cin >> n;
	f[1] = 0;
	for (int i=2;i<=n;i++){
		f[i] = 99999;
		for (int j=1;j<=i;j++){
			f[i] = min(f[i],max(f[j-1],f[i-j])+1);
		}
	}
	double ans = 1.0;//初始代价 
	for (int i=1;i<=n/2;i++) ans+=f[i]*1.0/(n-i+1);
	for (int i=n/2+1;i<=n;i++) ans+=f[n-i+1]*1.0/i;
	printf("%.10lf",ans);
    return 0;
}
```

输出 10.977179。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
/*
10.977179
*/
int n;
int a[100010];
int b[100010];
int ans[100010];

bool v[100010];

double qwq;

int query(int l,int r,int k){
	//希望求第 k 小，但是问交互库第 k 大。 
	k = (r-l+1)-k+1;
	qwq+=1.0/(r-l+1);
	cout << "? " << l << " " << r << " " << k << endl;
	int x;
	cin >> x;
	return x;
}
int G[100010];

int find(int l,int r,vector<int> u){
	u.push_back(0);
	sort(u.begin(),u.end());
	for (int i=1;i<=n;i++) G[i] = 0;
	for (auto j : u) G[j] = 1;
	
	vector<int> maybe;
	G[0] = 0;
	for (int i=1;i<=n;i++){
		if(G[i]==0) maybe.push_back(i);
		G[i]+=G[i-1];
	}
	
	int L = 0,R = maybe.size()-1;
	while(L<R){
		
		int mid = (L+R)/2;
		int king = query(l,r,G[maybe[mid]]+1);
		if(king==u[G[maybe[mid]]+1]){
			//不在这里哦
			L = mid+1;
		}
		else if(king==u[G[maybe[mid]]])R = mid-1;
		else return king;
	}
	return maybe[L];
}

void solve(){
	cin >> n;
	for (int i=1;i<=n;i++) v[i] = 0;
	vector<int> Z;
	for (int i=1;i<=n/2;i++){
		int q = query(1,n/2,i);
		v[q] = 1;
	}
	for (int i=n/2;i>=1;i--){
		vector<int> u;
		for (int j=1;j<=n;j++) if(v[j]==0) u.push_back(j);
		for (int j=i+1;j<=n/2;j++) u.push_back(ans[j]);
		ans[i] = find(i,n,u);
	}
	for (int i=n/2+1;i<=n;i++){
		vector<int> u;
		for (int j=1;j<=n;j++) if(v[j]==1) u.push_back(j);
		for (int j=i-1;j>n/2;j--) u.push_back(ans[j]);
		ans[i] = find(1,i,u); 
	}
	cout << "! ";
	for (int i=1;i<=n;i++) cout << ans[i] << " ";
	cout << endl;
}

signed main()
{
	int t;
	cin >> t;
	while(t--) solve();
	return 0;
}
```

![](https://cdn.luogu.com.cn/upload/image_hosting/11xy08ru.png)

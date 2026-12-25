哈哈。考场上没 rush 出来，拿了本题大众暴力分跑路了。然而赛后发现本题其实并没有往年题目难。

这种问题肯定去想 dp，可以考虑对时间轴上 dp，令
$dp_i$
表示第 $i$ 天**不**打卡的最大能量，显然从上一天不打卡的位置转移，不妨设为 $j$，那么转移可以写成 

$$dp_i\leftarrow dp_j+w(j+1,i-1)-(i-j-1)d$$

的形式，要求 $i-j-1\le k$。其中 $w(l,r)$ 表示所有被 $[l,r]$ 完全包含的线段的价值之和。直接暴力做是 $O(nk)$ 的。线段树优化一下可以做到 $O(n\log n)$。

如果 $n\leq 10^9$，假设你真的把所有的 $dp_i$ 求出来了，你会发现有一堆连续段，换而言之就是 $dp$ 有用的决策点并不多。我们观察到是不打卡的。如果决策点有效，那么第 $i-1$ 天是要打卡的。所以，我们只需要记录一部分 $dp_i$ 的值，不难发现 $i$ 就是所有的 $l_i-1$ 以及 $r_i+1$。即下一天打卡，上一天打卡的所有点。

于是，我们可以直接离散化掉所有的 $l_i-1,r_i+1$。把 $dp$ 数组放到线段树上，重新考虑转移：


$$dp_i\leftarrow dp_j+w(j+1,i-1)-(i-j-1)d$$

$k$ 的限制在离散化后的作用显然是限制 $j$ 的转移点，考虑将所有线段发配到右端点上，在之前的 dp 的转移点上更新 $w_i$。换句话说，我们可以扫描线地更新每条线段的贡献。而 $d$ 的限制是比较烦人的，可以考虑**参变分离**。对于 $d$ 的话，可以在求 $dp_i$ 的步骤上解决。线段树重新维护为 $dp_i+i\times d$ 的区间最大值。直接转移即可，这样搞完之后恰好就会让 $(i,j)$ 的 $d$ 被减掉。

时间复杂度 $O(m\log m)$。尽量别写动态开点。同机房有人没有离散化导致常数太大挂成 $76$。
```cpp
//维护区间加，区间查询最大值的线段树已跳过
void solve(){
	cin>>n>>m>>k>>p;
	int tot=0;
	F(i,1,m){
		int x,y; cin>>x>>y;
		a[i]=x-y+1,b[i]=x;
		cin>>w[i];
		lsh[++tot]=a[i]-1;
		lsh[++tot]=b[i]+1;
	}
	sort(lsh+1,lsh+tot+1);
	int len=unique(lsh+1,lsh+tot+1)-lsh-1;
	F(i,1,m) c[i]=lower_bound(lsh+1,lsh+len+1,a[i]-1)-lsh; 
	F(i,1,m) d[i]=lower_bound(lsh+1,lsh+len+1,b[i]+1)-lsh; 
	vector<vector<int>>qr(len+1,vector<int>()); 
	F(i,1,m) qr[d[i]].push_back(i);
	// F(i,1,m) cout<<c[i]<<' '<<d[i]<<' '<<w[i]<<'\n';
	seg::clear(len);
	lsh[0]=0;
	seg::update(1,1,len,1,1,lsh[1]*p);
	int ans=0,lim=0;
	F(i,2,len){
		for(int j:qr[i]) seg::update(1,1,len,1,c[j],w[j]);
		for(;lsh[i]-lsh[lim]-1>k;++lim);
		chkmax(ans,seg::query(1,1,len,lim,i-1)-(lsh[i]-1)*p);
		if(i==len) cout<<ans<<'\n';
		seg::update(1,1,len,i,i,ans+lsh[i]*p);
	}
}
```

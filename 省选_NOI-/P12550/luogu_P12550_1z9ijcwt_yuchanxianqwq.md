## 问候

做起来脑浆迸裂的一道题。差点切，得意了很久，发现错了就没时间写了。

## 析

显然，两块字母上可以交换（例如前 `A` 后 `B`）的极长同字母块的交换次数是其长度积。

考虑将极长同字母块缩到一起。

::::success[代码里有字母与值的映射]

```cpp
struct node
{
	int lsc ,tp; // 长度和种类
} qaq[maxn];


bool ok (node a ,node b) // 字母上可以交换
{
	return (b.tp % 3 == (a.tp + 1) % 3); // a -> 1 ,b -> 2 ,c -> 3 
}
```

::::

然后我们发现交换是不具有传递性的。若块甲，乙，丙顺次紧邻，块甲交换块乙后不能再交换块丙。

::::success[证明]

反证。如果可以呢。

每一个字母都只在一条交换规则中作为较靠前的，另一种作为较靠后的。

于是乎甲在与乙交换的那条交换规则中在前面，亦在与丙交换的那条交换规则中在前面，于是这是同一条规则，乙和丙的字母是一样的。那你不缩到一起，等着过年？

::::

::::error[然后你就会了]

设 $f_i$ 表示前 $i$ 个块，块 $i$ 未参与交换（令这里的交换指前 $i$ 个块的内部交换），最多交换次数。

设 $g_i$ 表示前 $i$ 个块，**原来的**块 $i$ 参与了交换（令这里的交换指前 $i$ 个块的内部交换），最多交换次数。

然后考虑和上一个块能不能换，参与不参与换，以此随便转移。

答案等于 $\max (f_top ,g_top)$。$top$ 表示有多少块。

::::

假点：若块甲，乙，丙顺次紧邻，块甲交换块乙后和块丙融为一体。

这个就假完了。

::::error[naive 做法]

设 $f_i$ 表示前 $i$ 个块，块 $i$ 未参与交换（令这里的交换指前 $i$ 个块的内部交换），最多交换次数。

设 $g_i$ 表示前 $i$ 个块，**原来的**块 $i$ 参与了交换（令这里的交换指前 $i$ 个块的内部交换），最多交换次数。

然后往前枚举形如 `ABABABABAB` 的块串，然后考虑参与不参与换，随便转移。

答案等于 $\max (f_top ,g_top)$。$top$ 表示有多少块。

::::

这个是不是全串是 `ABABABABAB` 就超时了。

::::success[然后我们发现]

![](https://cdn.luogu.com.cn/upload/image_hosting/qgns67wp.webp)

于是乎，`ABABABABAB` 区间 $[l ,r]$ 可以转化至 $[l ,r]$，$[l + 1 ,r - 1]$，$[l ,r - 1]$，$[l + 1 ,r]$ 四个计算价值的转移区间。转移条件是起始点未被交换过。

于是随便转移。均摊 $O (top)$。

::::

## 码

::::info[Code.]

```cpp
#include <bits/stdc++.h>
//#pragma optimize ("Ofast")
#define int long long
#define endl "\n"
#define y1 qht_yjx
#define hash ZhaoAk
#define maxn 1000005
#define nullptr 0
#define mod 998244353ll
#define I ios :: sync_with_stdio (0);
#define AK cin.tie (0);
#define CSP cout.tie (0);


using namespace std;


struct node
{
	int lsc ,tp;
} qaq[maxn];


bool ok (node a ,node b)
{
	return (b.tp % 3 == (a.tp + 1) % 3); // a -> 1 ,b -> 2 ,c -> 3 
}


int top ,n ,f[maxn] ,g[maxn];


vector <int> vec[maxn];


string s;


void create (int len ,char lst)
{
	qaq[++ top] = {len ,(int) (lst - 'A' + 1)};
	return ;
}


int calc (int l ,int r)
{
	int ans = 0 ,sum = 0;
	if (! ok (qaq[r - 1] ,qaq[r]))
		r --;
	if (r <= l)
		return 0;
	for (int i = r ;i >= l ;i --)
	{
		if ((i - r) & 1)
			ans += qaq[i].lsc * sum;
		else
			sum += qaq[i].lsc;
	}
	return ans;
}


void Gogogo()
{
    cin >> n >> s;
	s = "$" + s;
	
	char lst = s[1];
	int len = 1;
	top = 0;
	for (int i = 2 ;i <= n ;i ++)
	{
		if (s[i] == lst)
			len ++;
		else
			create (len ,lst) ,len = 1 ,lst = s[i];
	}
	create (len ,lst);
	for (int i = 0 ;i <= top ;i ++)
		f[i] = g[i] = 0;
	
    for (int i = 0 ;i <= top + 1 ;i ++)
		vec[i].clear ();
    qaq[top + 1] = {0, 0};
    
    int L = 1;
    int cnt[4] = {0, 0, 0, 0};
    int distinct = 0;
    
    for (int i = 1 ;i <= top ;i ++)
	{
        int tp = qaq[i].tp;
        if (cnt[tp] == 0)
			distinct ++;
        cnt[tp] ++;
        while (distinct > 2)
		{
            int tpL = qaq[L].tp;
            cnt[tpL] --;
            if (cnt[tpL] == 0)
				distinct --;
            L ++;
        }
        
        vec[i].push_back (L - 1);
        if (L < i)
			vec[i].push_back (L);
    }
    
    for (int i = 1 ;i <= top ;i ++)
	{
        f[i] = max(f[i - 1] ,g[i - 1]);
        if (vec[i] != vec[i + 1] || vec[i] != vec[i + 2])
			for (int j : vec[i])
			{
				int cost = calc (j + 1 ,i);
				g[i] = max(g[i] ,max (f[j] ,g[j]) + cost);
			}
    }
    cout << max (f[top] ,g[top]) << endl;

	return ;
}


signed main ()
{
	I AK CSP
	
	freopen ("abc.in" ,"r" ,stdin);
	freopen ("abc.out" ,"w" ,stdout);

	int T;
	cin >> T;
	
	while (T --)
		Gogogo ();
	
	return !!!!! ("ShZhao" && "SHzhao");
}

```

::::

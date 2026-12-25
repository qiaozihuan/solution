# 题解：P8098 [USACO22JAN] Tests for Haybales G

首先既然是金组题输入肯定不可能直接用，对于这题我们发现如果把 $j_i$ 变成 $j_i + 1$ 然后让它代表第一个大于 $x_i$ 加 $k$ 的要好搞得多。

然后自然就是建树。此时发现一个非常不严谨的东西，$x_i$ 约等于他所在的高度乘以 $k$。但是这也非常金组。因为此时我们可以把它形式化成 $x_i = h_i \cdot k + a_i$ 其中 $h_i$ 是他在树上的高度而 $a_i$ 是一个我们需要为每一个 $i$ 找出的值。

最后当然就是找 $a_i$，作为一道金组题都到这一步了那 $a_i$ 肯定不会太复杂，应该就是 DFN 之类的。由于我们需要同一层内编号最大的得到最大的 $a_i$，且一个大编号节点的儿子加上 $k$ 也要比这个节点的小编号兄弟大。所以大编号节点的儿子的需要得到比深度更浅但是编号更小的点更大的 $a$。考虑先遍历编号最大的儿子然后让 DFN 递减而非递增就完美满足 $a$ 的要求了。

```cpp
/*
ok so this is how gold is different from silver
literally this problem has easier implementation than an AVGERAGE silver problem yet its purple
on luogu
both the idea on "what we should be looking for" and the result on "what we need to actually do" are
big brain
first we have to transform the given into something better(this is always step 1!) notice "last" thats <=
x[i] + k is gross, how about first thats > x[i] + k? thats much better so j[i]++ for everything and now
we have it



now obviously we make a tree duh(unless ur stuck on trying to dp like i was ugh) now we need to realize this
very vague abstract thing thats gonna guide the rest of our problem solving process = 
we have to notice the value of a node is "approximately" its height on the tree * k

and this is absolutely ridiculous at first glance cuz the "approximately" 
**but in coding nothing is ridiculous**

when we think about it more closely, this first "hunch" this "intuition" can be formalized into
x[i] = h[i] * k + a[i]
we just gotta find the right a[i](which obviusly < k) to satisfy one condition actually = 
the x[sons of a node i namely j] + k MUST be > x[all other nodes < i on the same height as i]



now time for the 2nd big brain part, now that we know what we're looking for what exactly is it?
well this value "a[i]" needs to be greater for the sons of a larger node than all the smaller nodes
of the same level, hmm smells like dfn doesnt it? yes it does, its reverse of dfn basically, we always
go to largest son first and the a[i] is just a dfn that starts from k - 1 and decrease as we dfs on
*/
#include<bits/stdc++.h>
#define INF 1000000000000005
#define maxn 100005
#define maxm maxn - 5
#define int long long
typedef long long ll;
using namespace std;
int n, j[maxn], k, rdfn;
//i hate this now my loop variable can't be j OR k thanks alot usaco
int h[maxn], a[maxn];
vector<int> e[maxn];
void dfs(int x){
	a[x] = rdfn;
	rdfn--;
	h[x] = h[j[x]] + 1;
	for(auto i: e[x]){
		dfs(i);
	}
}
signed main(){
	cin>>n;
	k = n + 1;
	//this way our a[i]s can take all of 0 to n + 1
	rdfn = k - 1;
	//largest possible a[], given to n + 1
	for(int i = 1; i <= n; i++){
		cin>>j[i];
		j[i]++;
		//now j is first thats > x[i] + k
		e[j[i]].push_back(i);
	}
	for(int i = 1; i <= n + 1; i++){
		sort(e[i].begin(), e[i].end(), greater<int>() );
	}
	
	//rn the h will be depth, we'll reverse all the h at the end so its height
	dfs(n + 1);
	
	cout<<k<<endl;
	for(int i = 1; i <= n; i++){
		int hei = h[1] - h[i];
		//now its height not depth
		cout<<hei * k + a[i]<<endl;
	}
	return 0;
}

```

唉金组就是和银组不一样。

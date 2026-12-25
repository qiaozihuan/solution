考虑第一步，你发现唯一确定性做法是执行 $p[0]-1$，其余选项均导向不确定结果。接着考虑，如果查出来 $|L|=1$ 那么就知道了 $p[1]$，否则我们必须保证之后的询问比 $p[1]$ 小，几乎唯一的方案是查询当前 $L$ 内元素权值平均值，这样保证能买到元素又买不到 $1$。

由上述结论推导可以得到一个做法，我们每次从某个已知 $p$ 的后一个未知位置 $x$ 开始，第一步查询 $p[x-1]-1$，之后若得到一个集合，递归子问题查询其平均值，完成后集合内一个后缀的 $p$ 已知，我们将他们去除再算平均值重复上述操作，直到集合大小为 $1$，于是已知 $p[x]$，顺手枚举一下当前 $>x$ 的所有合法起点保证整个后缀均被求出。

考虑操作次数，发现无需考虑，就算每次只买一个都只有 $4950<5000$ 次操作。

考虑保证过程中始终满足 $i$ 的个数不超过 $i$。考虑以一个位置作为 $L$ 队首只会有一次查询，因此 $i$ 位置被查询次数必然不超过 $i$。

```cpp
const int N=105;

int n;
ll p[N];
int cnt[N];

void solve(ll v){
	auto [bv,sm]=transaction(v);sm=v-sm;
	for(auto i:bv)++cnt[i];
	int x=bv.front();
	while(!p[x]){
		while(p[bv.back()])sm-=p[bv.back()],bv.pob();
		if(bv.size()==1)p[x]=sm;
		else{
			ll tv=sm/bv.size();
			solve(tv);
		}
	}
	repl(i,x+1,n)if(!p[i])solve(p[i-1]-1);
}
void buy_souvenirs(int nn,ll P0) {
	n=nn;p[0]=P0;
	solve(p[0]-1);
	repl(i,1,n)while(cnt[i]<i)transaction(p[i]),++cnt[i];
}
```

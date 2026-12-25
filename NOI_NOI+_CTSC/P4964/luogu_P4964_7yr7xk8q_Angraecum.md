>善于隐藏自己的精明，才称得上是最大的精明。
>——拉罗什福科《道德箴言录》

首先注意 $d_i$ 的意义是 $i$ 能**接收** $[i-d_i,i+d_i]$ 的人发的消息，而不是 $i$ 能给其他人**发**消息的范围。

$O(n^2)$ 做法是直接暴力让 $i$ 和 $[i-d_i,i+d_i]$ 内的所有点连指向 $i$ 的边，查询就直接对每个点 dfs 一遍，如果遍历过了就不额外 dfs 了，单次查询均摊下来是 $O(n^2)$ 的。

最大的问题在于边数过多，其实画画图就能发现对于每个 $i$ 只需要向左右两边最近的**能收到他的消息**的点连边就行了，因为这样相当于只保留了必要的边，不改变连通性，就把边数降到了 $O(n)$ 级。这个过程可以用单调栈搞。

但查询如果还是每次重做一遍 dfs 就是 $O(nm)$ 的，而这题又强制在线。但是注意到学生能力 $w_i$ 和每次查询的难度 $x$ 都是 $<n$ 的，这启示我们从值域入手。到这里想法都是很自然的。

因为修改操作只会修改路哥一个人（他对每道题只有做出来或没做出来的情况），并且值域小，所以可以想到预处理每个难度 $x$ 的答案。

做题人数显然和题目难度成正比，所以我们可以提前对学生按能力**降序**排序，然后降序枚举难度 $x$ 双指针处理答案。我们做两遍这样的操作记录路哥是否做出这道题时的答案就行了。

复杂度 $O(n\log n)$，瓶颈在于对学生排序，可以桶排优化，但很奇怪我桶排是错的。

代码不难实现：


```cpp
ll AK; //路哥的能力值
struct xx{
	ll v,id;
	bool operator <(const xx &b)const{
		return v>b.v;
	}
}a[N];
ll st[N],l[N],r[N],res;
ll ans[N][2];
bool vis[N];
void dfs(ll u){
	if(vis[u]||!u) return;
	vis[u]=1,++res;
	if(l[u]) dfs(l[u]);
	if(r[u]) dfs(r[u]);
}
int main(){
    scanf("%d %d %d", &n, &m, &c);
    scanf("%llu %d %d %d %d", &seed, &mind, &maxd, &mfq, &k);
    generate();
    for (int i = 1; i <= k; i++){
        int p, t;
        scanf("%d %d", &p, &t);
        d[p] = t;
    }
    AK=w[c];
    for(int i=1;i<=n;++i) a[i]={w[i],i};
    sort(a+1,a+n+1);
    for(int i=1,j=0;i<=n;++i){
    	while(j&&st[j]+d[st[j]]<i) --j;
    	if(j) l[i]=st[j];
		st[++j]=i;
	}
	for(int i=n,j=0;i>=1;--i){
		while(j&&st[j]-d[st[j]]>i) --j;
		if(j) r[i]=st[j];
		st[++j]=i;
	}
	for(int x=n-1,i=1;x>=0;--x){
		while(i<=n&&a[i].v==x){
			if(a[i].id!=c) dfs(a[i].id);
			++i;
		}
		ans[x][0]=res;
	}
	res=0;
	memset(vis,0,sizeof(vis));
	dfs(c); //注意路哥的能力值是不定的，所以必须单独处理（符合路哥独狼形象）
	for(int x=n-1,i=1;x>=0;--x){
		while(i<=n&&a[i].v==x){
			if(a[i].id!=c) dfs(a[i].id);
			++i;
		}
		ans[x][1]=res;
	}
    lxl lastans = 0, finalans = 0;
    for (int i = 1; i <= m; i++){
        int opt, x;
        getOperation(lastans, opt, x);
        if (opt == 1){
            // 在这里执行询问操作，并用答案的表达式替代下面的 ___.
            lxl ___;
			if(x>AK) ___=ans[x][0];
			else ___=ans[x][1]; 
            finalans = (finalans * 233ll + ___) % 998244353;
            lastans = ___;
        }
        else{
            // 在这里执行修改操作.
            AK=x;
        }
    }
    printf("%lld\n", finalans);
    return 0;
}
```

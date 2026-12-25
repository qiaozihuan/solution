### [[USACO08OPEN] Cow Neighborhoods G](https://www.luogu.com.cn/problem/P2906)

- 并查集

**Sol:** 限制一是曼哈顿距离，不方便处理，套路性地考虑转化为切比雪夫距离，则原来的点 $(x,y)$ 变成了 $(x+y,x-y)$，看做把坐标轴旋转了 $45\degree$。那么限制变为 $\max(|X_i-x_i|,|Y_i-y_i|)\le C$。

再看到限制二，邻居的关系是有传递性的，很容易想到用并查集维护联通性，那么社区数量就是联通块数量，最大社区就是最大联通块大小。

重新观察限制一的式子，我们要满足两维的条件，可以模仿**二维偏序**，通过排序处理一维，用数据结构处理另一位。具体地，将坐标以 $x_i$ 第一关键字，$y_i$ 第二关键字排序，然后数据结构处理 $y_i$。这样，我们做到 $i$ 的操作时，先把 $x_i-x_j\ge C$ 的点 $j$ 删除，由排序保证的单调性，这些被删除的点一定不满足 $i$ 之后的点的条件。朴素的想法是将数据结构中的每个点与 $y_i$ 判断，但这样做是平方的。其实只需要找到 $y_i$ 的前驱和后继。判断是否满足 $|Y-y_i|\le C$ 合并即可。

证明：先考虑 $y_i$ 的后继部分，设后继为 $a$，满足了 $y_a-y_i\le C$，考虑任意一个 $y_b\ge y_a$ 的 $b$，若 $y_b-y_i\le C$，则会在朴素做法时直接与 $y_i$ 合并，但注意到三个条件 $y_b-y_i\le C$，$y_a-y_i\le C$，$y_b\ge y_a$，所以 $y_b-y_a\le C$。也就是说，后续的操作中会将 $y_b$ 和 $y_a$ 合并，不用在本次合并。前驱部分的证明同理。

数据结构可以平衡树，使用 set 更加简洁，注意边界问题，可以加入极大值和极小值防止越界。时间复杂度 $O(n\log n\cdot\alpha(n))$。

附上双倍经验题：[[TJOI2012] 炸弹](https://www.luogu.com.cn/problem/P5193)。

**Idea:** 先套路性转化距离，然后把类比处理偏序问题处理本题的二维限制。观察到后续会进行的合并简化合并，优化复杂度。

```cpp
const int N=2e5+10,mod=998244353;
#define int ll
int n,d,tot;
struct node{
	int x,y,id;
}a[N];
bool operator<(node a,node b){return a.y<b.y;}
multiset<node> s;
int fa[N],v[N];
int find(int x){
	if(x==fa[x]) return x;
	return fa[x]=find(fa[x]);
}
void merge(int x,int y){
	int fx=find(x),fy=find(y);
	if(fx!=fy){
		v[fy]+=v[fx];
		fa[fx]=fy;
		tot--;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>n>>d;
	tot=n;
	for(int i=1,x,y;i<=n;++i){
		cin>>x>>y;
		v[i]=1;
		a[i].x=x+y;
		a[i].y=x-y;
		a[i].id=fa[i]=i;
	}
	sort(a+1,a+1+n,[](node a,node b){return a.x<b.x;});
	int head=1;
	node p;
	p.x=0,p.y=1e10,p.id=0;
	s.insert(p);
	p.x=0,p.y=-1e10,p.id=0;
	s.insert(p);
	s.insert(a[1]);
	for(int i=2;i<=n;++i){
		while(a[i].x-a[head].x>d) s.erase(s.find(a[head])),head++;
		auto it=s.lower_bound(a[i]);
		p=*it;
		if(p.y-a[i].y<=d) merge(p.id,a[i].id);
		p=*--it;
		if(a[i].y-p.y<=d) merge(p.id,a[i].id);
		s.insert(a[i]);
	}
	cout<<tot<<" "<<*max_element(v+1,v+1+n)<<endl;
	return 0;
}
```

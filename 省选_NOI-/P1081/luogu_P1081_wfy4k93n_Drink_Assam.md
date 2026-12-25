如果知道了每个人在每个城市会走到哪，可以直接倍增：求出三个数组，分别表示在每个人在每个城市走 $2^j$ 会走到哪、小 $A$ 会走几步、小 $B$ 会走几步。我觉得难点是求每个人在每个城市会走到哪。

因为他们永远只会往右走，所以可以从右往左把城市海拔放到平衡树里，最近、次近必然是前驱、前驱的前驱、后继、后继的后继中的两个。但是我们没必要手写一个平衡树（谁懂啊我手写 72 行 Treap 然后 [30 分](https://www.luogu.com.cn/record/219576601)），利用 `map` 维护一个递增的双向链表，依然可以 $O(1)$ 时间求前驱与后继。

具体实现看代码。
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <map>
#define inf 1000000001ll
#define int long long
using namespace std;
const int N=100001;
int pblc; // h[i]=pblc，tmpcmp()会用到
bool tmpcmp(const pair<int,int>& x,const pair<int,int>& y) { // 用于后面求离城市最近与次近
	if(!x.second) return 0;
	if(!y.second) return 1;
	if(abs(x.first-pblc)!=abs(y.first-pblc))
		return abs(x.first-pblc)<abs(y.first-pblc);
	else return x.first<y.first;
}
struct info {
	int a,b;
	info(const int __a=0,const int __b=0): a(__a),b(__b) {}
	info operator +(const info &o) const { // 距离相加
		return info(a+o.a,b+o.b);
	}
} dis[2][N][20];
int n,m,x0,h[N],st[2][N][20];
// dis[0/1][i][j].a 表示【0为小A，1为小B】从城市i走2^j步后小A走的步数
// dis[0/1][i][j].b 表示【0为小A，1为小B】从城市i走2^j步后小B走的步数
// st[0/1][i][j] 表示【0为小A，1为小B】从城市i走2^j步后到达的位置
int gcd(int x,int y) { // 简单快速GCD
	if(x<y) x^=y^=x^=y;
	while(y^=x^=y^=x%=y);
	return x;
}
void beizeng(int s,int x,int &sa,int &sb) {
	// 小A从城市s出发，给定x，最后小A走了sa步，小B走了sb步
	int now=sa=sb=0;
	for(int i=19;i>=0;i--) {
		if(st[now][s][i]&&dis[now][s][i].a+dis[now][s][i].b<=x) { // 能到达且路程不超
			x-=dis[now][s][i].a+dis[now][s][i].b; // 剩下能走的路少了
			sa+=dis[now][s][i].a,sb+=dis[now][s][i].b; // 两个人走得更多了
			if(!i) now^=1; // 走2^0步要换人
			s=st[now][s][i]; // 位置变了
		}
	}
}
map<int,int> mp;
int top,lft[N],rit[N]; // 双向链表，top为最后面的结点编号，lft为前驱，rit为后继
signed main() {
	cin.tie(nullptr)->sync_with_stdio(false);
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>h[i];
	for(int i=n;i>=1;i--) {
		mp[h[i]]=i; // 放到平衡树里
		auto tt=mp.upper_bound(h[i]); // 找后继
		if(tt==mp.end()) { // 没有比它高的，说明它最大，放到链表最后面
			if(top) { // 如果链表有最后面（即有元素）
				rit[top]=i;
				lft[i]=top;
			}
			top=i; // 更新最后面
		} else {
			const int pos=tt->second; // pos为后继城市的编号
			rit[i]=pos; // 插到它左边
			if(lft[pos]) {
				lft[i]=lft[pos];
				rit[lft[pos]]=i;
			}
			lft[pos]=i;
		}
		vector<pair<int,int> > tmp;
// 把前驱、前驱的前驱、后继、后继的后继放到 tmp 里。first为海拔，second为城市编号
		tmp.push_back(make_pair(h[lft[i]],lft[i]));
		tmp.push_back(make_pair(h[lft[lft[i]]],lft[lft[i]]));
		tmp.push_back(make_pair(h[rit[i]],rit[i]));
		tmp.push_back(make_pair(h[rit[rit[i]]],rit[rit[i]]));
		pblc=h[i]; // 全局变量，用于比较
		sort(tmp.begin(),tmp.end(),tmpcmp); // 按离城市i的距离升序排序
		if(tmp[0].second) // 如果存在最近
			st[1][i][0]=tmp[0].second,dis[1][i][0].b=abs(h[i]-tmp[0].first);
		if(tmp[1].second) // 如果存在次近
			st[0][i][0]=tmp[1].second,dis[0][i][0].a=abs(h[i]-tmp[1].first);
	}
	for(int j=1;j<=n;j++) { // 走2^1步的倍增，走2^0步后会换人所以要特别处理
		st[0][j][1]=st[1][st[0][j][0]][0];
		st[1][j][1]=st[0][st[1][j][0]][0];
		dis[0][j][1]=dis[0][j][0]+dis[1][st[0][j][0]][0]; // 重载了“+”
		dis[1][j][1]=dis[1][j][0]+dis[0][st[1][j][0]][0];
	}
	for(int i=2;i<20;i++)
		for(int j=1;j<=n;j++) { // i>=2，走2^i步的倍增，走2^(i-1)步后依然是本人
			st[0][j][i]=st[0][st[0][j][i-1]][i-1];
			st[1][j][i]=st[1][st[1][j][i-1]][i-1];
			dis[0][j][i]=dis[0][j][i-1]+dis[0][st[0][j][i-1]][i-1];
			dis[1][j][i]=dis[1][j][i-1]+dis[1][st[1][j][i-1]][i-1];
		}
	cin>>x0>>m;
	int ans1=0,mo=0,hb=-inf,son=1;
	// ans1为当前第一问的答案，mo为比值的分母，son为分子，hb是当前答案对应城市的海拔
	for(int i=1;i<n;i++) { // 找第一问的答案（不可能是n，因为没得走）
		int s=i,x=x0,sa,sb;
		beizeng(s,x,sa,sb);
		if(!sb) { // 比值无穷大。
			if(!mo&&h[i]>hb) ans1=i,hb=h[i]; // 比海拔
			continue;
		}
		const int gg=gcd(sa,sb);
		sa/=gg,sb/=gg; // 约分
		if(!mo) // 当前答案的比值为无穷大
			son=sa,mo=sb,ans1=i,hb=h[i];
		else if(sa*mo<sb*son)
			// sa/sb<son/mo <=> sa/sb*(sb*mo)<son/mo*(sb*mo) <=> sa*mo<sb*son
			son=sa,mo=sb,ans1=i,hb=h[i];
		else if(sa*mo==sb*son&&h[i]>hb) // 比值相同，看海拔
			son=sa,mo=sb,ans1=i,hb=h[i];
	}
	cout<<ans1<<'\n';
	for(int s,x,sa,sb;m--;) { // 找第二个问题的答案
		cin>>s>>x;
		beizeng(s,x,sa,sb);
		cout<<sa<<' '<<sb<<'\n';
	}
	return 0;
}
```
这是我第三道独自 AC 的紫题。

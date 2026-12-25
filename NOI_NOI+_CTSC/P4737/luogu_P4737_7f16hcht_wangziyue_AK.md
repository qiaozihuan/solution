因为栅栏显然会把平面分成若干联通块。这道题离线后可以分成两个部分，第一部分是先找到被栅栏围成的每个联通块内的点数，第二步是算出每个栅栏柱实际围了多少个点。
## Part 1
首先每个点属于的联通块是上边界高于它的右边界最靠左的联通块。那我们把所有点和栅栏柱扔到一起按纵坐标排序，用一个按横坐标排序的 set 维护即可。但这样说不完整，因为一个栅栏柱所拥有的联通块可能被另一个放的更早的栅栏柱截胡一部分，所以我们考虑按纵坐标排序后它一旦被截胡那么在它下方它已经不会产生任何影响了，所以考虑加入一个栅栏柱后往左考虑，假如加入时间大于它就扔出 set，否则它就被拦住了，那么就停止截胡。因为所以栅栏柱至多只会被有效截胡一次，所以复杂度为  $O((n+m)\log{m})$。
## Part 2
那么我们知道每个联通块的点数后如何计算每个栅栏柱的答案呢？考虑每个栅栏柱能对它造成贡献的是它本身，以及完全属于它内部且时间晚于它的联通块。那么我们将每个栅栏柱向上边界高于它的右边界最靠左的联通块连边，建出一棵树，然后贡献就变成了子树中时间晚于它的权值和，那么我们考虑按时间排序，那么获取到子树和后它的祖先就不能获取到它的贡献了，那么就把它连向父亲的边断开。现在问题就变成了删边，求子树和。正着做难以维护，把问题反过来，就变成了加边，求子树和，用并查集即可轻松维护。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=6e5+5;
typedef pair<int,int> pii;
#define fi first
#define se second
typedef set<pii>::iterator si;
int n,m,fa[N],cnt[N],res[N],f[N];
set<pii> se;
struct xx{ 
	int x,y,t;
	inline bool operator <(const xx &ay) const{
		if(y!=ay.y) return y>ay.y;
		return t>ay.t;
	}
}a[N];
int find(int x){ return x==f[x]?x:find(f[x]); }
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d%d",&a[i].x,&a[i].y);
		a[i].t=0;
	}
	scanf("%d",&m);
	for(int i=1;i<=m;i++){
		scanf("%d%d",&a[n+i].x,&a[n+i].y);
		a[n+i].t=i;
	}
	sort(a+1,a+n+m+1);
	//Part 1
	for(int i=1;i<=n+m;i++){
		pii nw={a[i].x,a[i].t};
		if(!a[i].t){
			si it=se.lower_bound(nw);
			if(it==se.end()) continue;
			cnt[(*it).second]++;
		}else{
			se.insert(nw);
			si it=se.find(nw);it++;
			if(it!=se.end()) fa[a[i].t]=(*it).second;
			while(!se.empty()){
				si it=se.find(nw);it--;
				if((*it).se>a[i].t) se.erase(it);
				else break;
			}
		}
	}
	//Part 2
	for(int i=1;i<=m;i++) f[i]=i;
	for(int i=m;i;i--){
		int x=find(i); 
		res[i]=cnt[x];
		if(!fa[i]) continue;
		int y=find(fa[i]);
		f[x]=y,cnt[y]+=cnt[x];
	}
	for(int i=1;i<=m;i++) printf("%d\n",res[i]);
	return 0;
}
```

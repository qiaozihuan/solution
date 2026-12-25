# Dance Mooves
## 思路
   将 $x,y$ 交换后，$x$ 上的点到了 $y$，$y$ 上的点到了 $x$。那么如果我们将 $k$ 次交换全部处理完，能得到最开始从每个点出发，中间经过了哪些点，最后停在哪个点。那么我们再进行**一轮交换**(一轮交换表示 $k$ 次交换)，现在在 $i$ 的点会经历上一轮在 $i$ 的点相同的步骤。所以我们从这里得到启示：**先预处理出一轮交换后从每个点出发，经过的点和最后停留的点，然后这些信息我们可以重复利用**，从 $i$ 出发我们记最后停留的点为 $nxt[i]$。
   
   而且我们可以大胆猜测，从 $i$ 跑到 $nxt[i]$，再从 $nxt[i]$ 跑到 $nxt[ntx[i]]$，一直延续下去，一定会形成若干个环。与其说是猜测，不如说这是一个显然的结论，这种题的套路。此处环上的点只包括一轮交换后的起点和终点，中间到过的点我们不妨将他理解为 $i$ 到 $nxt[i]$ 的路径。
   
   现在我引入一些变量：
   $T$ 为在 $M$ 分钟内能进行多少轮交换。
   $rest$ 表示经过 $T$ 轮交换后还需要进行**几次**交换。
   ***
   好。在我们找出每个环后，记录环的大小，此处我用 $siz$ 表示。
   
   如果 $siz\leq T$，那么环上每个 $i$ 到 $nxt[i]$ 路径上的点，环上其他点都能经过。所以此时只需要统计环上点以及路径上点集合的大小即可。
   
   如果 $siz>T$，说明从 $i$ 出发只能依次经过环上 $T$ 个点。处理环上问题，我们破环成链，复制一倍在后面。那么我们可以维护一个大小为 $T$ 的区间，向后移动就加点，并删去离开区间的点，类似于滑动窗口。**注意：我们可能还有 $rest$ ,所以我们要将 $rest$ 分钟内能到的点也加入集合**
   
   综上：我们需要预处理出 $i$ 到 $nxt[i]$ 上的点，甚至可以预处理出 $rest$ 分钟内从 $i$ 出发能到达的点。找出每个环，记录环的长度。破环成链，维护一个滑动的窗口，以及点的集合。
## 代码
```c++
#include<bits/stdc++.h>
#define endl '\n'
#define fi first
#define se second
using namespace std;

typedef long long ll;
typedef pair<int,int> pii;

const int N=2e5+10;
const int INF=0x3f3f3f3f;

vector<int> res[N],pos[N];

pii a[N];
int p[N];//p[i]表示当前i这个位置这一轮是从p[i]出发的
int nxt[N];
int n;
ll k,m,rest,T;
bool v[N];

vector<int> cir[N];
int siz[N];

int cnt;

//找环，类似于tarjan
void Find(int x){
	int y=x;
	++cnt;
	do{
		v[y]=1;
		cir[cnt].push_back(y);
		y=nxt[y];
	}while(x!=y);
	siz[cnt]=cir[cnt].size();
}//end

int ans[N];
int t[N];//桶

int tot=0;//点的个数

//opt==1表示的是一轮交换
//opt==2表示的是rest次交换
//del同理
void add(int x,int opt){
	if(opt==1){
		for(int y:pos[x]){
			if(t[y]==0) tot++;
			t[y]++;
		}
	}
	else{
		for(int y:res[x]){
			if(t[y]==0) tot++;
			t[y]++;
		}
	}
}//end

void del(int x,int opt){
	if(opt==1){
		for(int y:pos[x]){
			if(t[y]==1) tot--;
			t[y]--;
		}
	}
	else{
		for(int y:res[x]){
			if(t[y]==1) tot--;
			t[y]--;
		}
	}
}//end

void solve(int id){
	if(siz[id]<=T){
		for(int x:cir[id]) add(x,1);
		for(int x:cir[id]) ans[x]=tot;
		for(int x:cir[id]) del(x,1);
		return;
	}
	else{
		for(int i=0;i<siz[id];i++){
			cir[id].push_back(cir[id][i]);
		}
		int l=0,r=T-1;
		
		for(int i=l;i<=r;i++) add(cir[id][i],1);
		add(cir[id][T],2);
		
		ans[cir[id][l]]=tot;
		while(l<siz[id]-1){
			if(l<=r) del(cir[id][l],1);
			del(cir[id][r+1],2);
			l++,r++;
			if(l<=r) add(cir[id][r],1);
			add(cir[id][r+1],2);
			ans[cir[id][l]]=tot;
		}
		for(int i=l;i<=r;i++) del(cir[id][i],1);	
		del(cir[id][r+1],2);
	}
}//end

int main(){
	
//	freopen("mooves.in","r",stdin);
//	freopen("mooves.out","w",stdout);
	
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	
	cin>>n>>k>>m;
	T=m/k;
	rest=m-k*T;
	
	for(int i=1;i<=k;i++){
		cin>>a[i].fi>>a[i].se;
	}
	
	for(int i=1;i<=n;i++){
		pos[i].push_back(i);
		res[i].push_back(i);
		p[i]=i;
	}
	
	for(int i=1;i<=k;i++){
		auto [x,y]=a[i];
		pos[p[x]].push_back(y);
		pos[p[y]].push_back(x);
		if(i<=rest){
			res[p[x]].push_back(y);
			res[p[y]].push_back(x);
		}
		swap(p[x],p[y]);
	}
	
	for(int i=1;i<=n;i++) nxt[p[i]]=i;
	for(int i=1;i<=n;i++){
		if(!v[i]){
			Find(i);//找环
			solve(cnt);
		}	
	}
	
	for(int i=1;i<=n;i++) cout<<ans[i]<<endl;
	
	return 0;
}//end
```

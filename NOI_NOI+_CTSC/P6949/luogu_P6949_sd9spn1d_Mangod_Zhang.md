首先我们发现三角形必须是由三条线段围成的（什么废话）。

方便起见，我们将由同一方向的单位边首尾相接的且两端不能再延长的边称为线段。

先考虑一个点，这就已经固定了两条线段了。不妨固定两个方向的斜线。那么这个点的贡献就是与两条斜线都相交的水平线段的条数。如下图：
![845fad089f48be3de85e72264dc5f115.png](https://cdn.luogu.com.cn/upload/image_hosting/thd2j6ym.webp)

我们可以记录 $L_{i,j}$ 表示 $(i,j)$ 这个点左侧沿水平方向最远延伸至的点的纵坐标，这样就可以通过 $L_{i,r}\le l$ 判断第 $i$ 行上 $l\sim r$ 这一段是否同属一条线段。但每个点仍需要 $O(r)$ 的时间统计每行的水平线是否满足要求。总复杂度 $O(r^2c)$ ，还需要优化。

发现相邻点有很多信息被重复统计了，于是我们先只固定左下-右上方向的那条线，再一行一行扫。此时，自固定的黑线出发的左上-右下方向的蓝线与水平红线的交点个数会被统计到答案中，见下图：
![76684f0f4ab7d28f6d7673e07b032bb7.png](https://cdn.luogu.com.cn/upload/image_hosting/dks1yzhv.webp)
这样的好处是红线上移一格，蓝线的相交情况变化不大。于是我们可以考虑使用树状数组维护红线上的交点。

类似 $L_{i,j}$ 的处理方式，记录左上方最远的行 $lu_{i,j}$。每条蓝线就被拆成两个操作。当扫到蓝红交点 $(i,j)$ 时将蓝线所在斜列加一，扫**过**第 $lu_{i,j}$ 时将该斜列减一，开一个 vector 维护操作按行排个序即可。交点 $(i,j)$ 要统计上 $L_{i,j}$ 到 $j-1$ 一段的答案。但是这只算了正三角形，所以还得倒着跑一遍，同时还需要维护右边的 $R_{i,j}$ 和右下的 $rd_{i,j}$。

另外蓝线是斜着的导致交点所在列会不停变化，所以代码里树状数组的下标是过黑线最右上端那个点的蓝线与当前蓝线的距离，这样下标是不变的。

每个点统计会耗费树状数组 $O(\log c)$ 的时间，总时间复杂度为 $O(rc \log c)$。

另外代码中采用对每个点存六个方向的边的方式。边方向：![bbba679c6d29a1a980a5908dd4142a7c.png](https://cdn.luogu.com.cn/upload/image_hosting/svcrxrqi.webp)

::::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
#define fi first
#define se second
#define top front
const int N = 3005;
bool v[N][N][6];//存图
short c,r,lu[N][N],rd[N][N],L[N][N],R[N][N];
long long ans,bit[N*2];
bool cmp(pii a,pii b){
	return a.fi>b.fi||(a.fi==b.fi&&a.se>b.se);
}
void add(int x,int d){
	for(;x<=4500;x+=x&-x) bit[x]+=d;
}
int ask(int x){
	if(!x) return 0; 
	int su = 0;
	for(;x;x-=x&-x) su+=bit[x];
	return su;
}
void read(){//读入
	cin >> r >> c;
	string s;
	getline(cin,s);
	for(int i = 1;i<=2*r-1;i++){
		getline(cin,s);
		int len = s.length();
		for(int j = 0;j<len;j++){
			if(i%4==1&&s[j]=='-'){
				v[i/2+1][j/4+1][0]=v[i/2+1][j/4+2][1]=1;
			}
			if(i%4==3&&s[j]=='-'){
				v[i/2+1][(j-2)/4+1][0]=v[i/2+1][(j-2)/4+2][1]=1;
			}
			if(i%4==2&&s[j]=='/'){
				v[i/2+1][j/4+1][5]=v[i/2][j/4+2][4]=1;
			}
			if(i%4==2&&s[j]=='\\'){
				v[i/2+1][j/4+1][3]=v[i/2][j/4+1][2]=1;
			}
			if(i%4==0&&s[j]=='/'){
				v[i/2+1][j/4+1][5]=v[i/2][j/4+1][4]=1;
			}
			if(i%4==0&&s[j]=='\\'){
				v[i/2+1][j/4+2][3]=v[i/2][j/4+1][2]=1;
			}
		}
	}
}
void work_rd_lu(int i,int type){//处理右上和左下的最远延伸行
	for(int nwr = type?1:i,nwc = type?i:1;nwr<=r&&nwc<=c-c/2;nwc+=(nwr%2==0),nwr++){
		queue<pii> wt;
        int st = nwr;//这一段最左上
		wt.push({nwr,nwc});
		while(nwr<=r&&nwc<=c-c/2&&v[nwr][nwc][2]){
			nwc+=(nwr%2==0),nwr++;
			wt.push({nwr,nwc});
		}
        int ed = nwr;//这一段最右下
		while(wt.size()){
			int topr = wt.top().fi,topc = wt.top().se;
			wt.pop();
			lu[topr][topc] = st;
			rd[topr][topc] = ed;
		}
	}
}
void work_lr(int i){//处理水平方向最远延伸
	for(int nwc = 1,nwr=i;nwc<=c-c/2;nwc++){
		queue<pii> wt;
		wt.push({nwr,nwc});
        int l = nwc;//这一段最左
		while(nwc<=c-c/2&&v[nwr][nwc][0]){
			nwc++;
			wt.push({nwr,nwc});
		}
        int r=nwc;//这一段最右
		while(wt.size()){
            int topc = wt.top().se;
			wt.pop();
			L[i][topc] = l;
			R[i][topc] = r;
		}
	}
}
void work_ru_ld(int i,int type){//按顺序处理每一条黑线段（左下-右上）
	for(int nwr = type?r:i,nwc = type?i:1;nwr>=1&&nwc<=c-c/2;nwc+=(nwr%2==0),nwr--){
		vector<pii> wt;
		wt.push_back({nwr,nwc});
		int st = nwr;//段内最左下
		while(nwr>=1&&nwc<=c-c/2&&v[nwr][nwc][5]){
			nwc+=(nwr%2==0),nwr--;
			wt.push_back({nwr,nwc});
		}
		int cnt = wt.size(),ed=nwr;//段长、段内最右上
		do{//从下往上统计倒三角
			vector<pii> upd;//维护删除操作
			for(int j = 0;j<cnt;j++){
				upd.push_back({lu[wt[j].fi][wt[j].se],wt[j].fi-ed+1});
			}
			sort(upd.begin(),upd.end(),cmp);//从下往上扫，行号从大往小
			int nw = 0;
			for(int j = 0;j<cnt;j++){
				while(nw<upd.size()&&upd[nw].fi>wt[j].fi){
					add(upd[nw++].se,-1);//删除lu比当前行低的蓝线
				}
				add(wt[j].fi-ed+1,1);//新蓝线
				int ll = L[wt[j].fi][wt[j].se];
				ans+=ask(wt[j].fi+wt[j].se-ll-ed+1)-ask(wt[j].fi-ed+1);//答案
			}
			for(int j = 0;j<cnt;j++){//清空
				add(wt[j].fi-ed+1,-1);
			}
			for(int j = 0;j<nw;j++){
				add(upd[j].se,1);
			}
		}while(0);
		
		do{//从上往下统计正三角
			vector<pii> upd;
			for(int j = 0;j<cnt;j++){
				upd.push_back({rd[wt[j].fi][wt[j].se],st-wt[j].fi+1});
			}
			sort(upd.begin(),upd.end());//上到下，行号从小到大
			int nw = 0;
			for(int j = cnt-1;j>=0;j--){
				while(nw<upd.size()&&upd[nw].fi<wt[j].fi){
					add(upd[nw++].se,-1);//删rd比当前行高的蓝线
				}
				add(st-wt[j].fi+1,1);//新蓝线
				int rr = R[wt[j].fi][wt[j].se];
				ans+=ask(rr-wt[j].se+st-wt[j].fi+1)-ask(st-wt[j].fi+1);//统计答案
			}
			for(int j = 0;j<cnt;j++){//清空
				add(st-wt[j].fi+1,-1);
			}
			for(int j = 0;j<nw;j++){
				add(upd[j].se,1);
			}
		}while(0);
	}
}
signed main(){
    ios::sync_with_stdio(0);
	read();
	for(int i = 1;i<=r;i+=2) work_rd_lu(i,0);//左上右下预处理
	for(int i = 2;i<=c-c/2;i++) work_rd_lu(i,1);
	for(int i = 1;i<=r;i++) work_lr(i);//水平线预处理
	for(int i = 1;i<=r;i+=2) work_ru_ld(i,0);//核心部分扫每一条黑线
	for(int i = 1+r%2;i<=c-c/2;i++) work_ru_ld(i,1);
	cout << ans;
}
```

::::

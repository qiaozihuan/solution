### 大致题意：
有一张地图，地图上的人要逃出这个山洞，图中有若干个洞口，每秒每个洞口可以逃出一个人，地图上的人每秒可以移动一格，但不能移动到墙上。求 $T$ 秒内最多能逃出多少人。

### 思路
首先注意到地图非常小，并且给的时间也非常小，每秒有限制，所以可以考虑网络流。  
将图中的出口拆成 $T$ 个点，每个点表示第 $T$ 秒钟的这个点。  
我们考虑计算一个人的位置到出口的位置的距离，不难得到这个距离即为过去的时间，这个直接最短路处理即可。  
过去后你可以选择任意一个时间逃离山洞，所以把出口对应时间大于距离的直接全部连边，流量全部设 $1$。  
然后源点指向所有人的位置，流量还是设 $1$，因为每个人1只需要统计最多一次贡献。  
最后让所有出口拆出的点指向汇点，流量依旧设为 $1$，因为每个出口每秒最多只能一个人通过。  
直接 dinic 跑最大流就做完了。
最短路我用的是 floyd，时间复杂度是 $O(R^3C^3)$  
接着不难发现我们建出来的图是个二分图，所以网络流的时间复杂度为 $O(RCT\sqrt{RCT})$。

### 代码
```cpp
#include <bits/stdc++.h>
#define int long long
#define Luogu return
#define _DEQUE_ 0
#define inf 1e18
#define mod 0x3B800001
#define pii pair<int,int>
#define lf(a,b) (a+b-1)/b*b/b
#define ld(a,b) a/b
#define F(i,l,r) for(int i=l;i<=r;i++)
#define E(i,r,l) for(int i=r;i>=l;i--)
#define pb push_back
#define ob pop_back
#define pf push_front
#define of pop_front
#define se second
#define fi first
using namespace std;
mt19937 rnd(time(0));

const int G=3,N=5e3+5;

int read(){
    int s=0,f=1;
    char c;
    c=getchar();
    while(!isdigit(c)){
        if(c=='-'){
            f=-1;
        }
        c=getchar();
    }
    while(isdigit(c)){
        s*=10;
        s+=(c-'0');
        c=getchar();
    }
    return s*f;
}

int qpow(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}

string trim(string s){
    int pos=s.find_first_not_of('0');
    if (pos==string::npos)return "0";
    return s.substr(pos);
}

bool isGreaterOrEqual(string a, string b) {
    if (a.size()!=b.size())return a.size()>b.size();
    return a >= b;
}

string add(string a, string b){
    int i=a.size()-1,j=b.size()-1;
    int carry=0;
    string res="";
    while(i>=0||j>=0||carry){
        int sum=carry;
        if(i>=0)sum+=a[i--]-'0';
        if(j>=0)sum+=b[j--]-'0';
        res+=(sum%10)+'0';
        carry=sum/10;
    }
    reverse(res.begin(),res.end());
    return res;
}

string sub(string a, string b){
    int i=a.size()-1,j=b.size()-1;
    int borrow=0;
    string res="";
    while(i>=0){
        int diff=(a[i]-'0')-borrow;
        if(j>=0)diff-= (b[j]-'0');
        if(diff<0) {
            diff+=10;
            borrow= 1;
        }else{
            borrow=0;
        }
        res+=(diff+'0');
        i--;
        j--;
    }
    reverse(res.begin(),res.end());
    return trim(res);
}

string mul(string a, string b) {
    if(a=="0"||b=="0")return "0";
    int n=a.size(),m=b.size();
    string res(n+m,'0');
    E(i,n-1,0){
        E(j,m-1,0){
            int mull=(a[i]-'0')*(b[j]-'0');
            int pos1=i+j;
            int pos2=i+j+1;
            int sum=mull+(res[pos2]-'0');
            res[pos2]=(sum%10)+'0';
            res[pos1]+=sum/10;
        }
    }
    return trim(res);
}   

string div(string a, string b) {
    if(!isGreaterOrEqual(a,b))return "0";
    string res="";
    string remainder="";
    F(i,0,(int)a.size()-1){
        remainder+=a[i];
        remainder=trim(remainder);
        int q=0;
        E(digit,9,0) {
            string product=mul(b,string(1,char('0'+digit)));
            if (isGreaterOrEqual(remainder, product)) {
                q=digit;
                break;
            }
        }
        string to_sub=mul(b,string(1,char('0'+q)));
        remainder=sub(remainder,to_sub);
        res+=char('0'+q);
    }

    return trim(res);
}

void fre(string a,string b){
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
}

struct Edge {
    int to, cap;
};

vector<Edge>edges;

vector<int>e[N];

int b[N],dis[N];

int n,m,s,t;

void add_edge(int u, int v, int w) {
    edges.push_back({v, w});
    e[u].push_back((int)edges.size() - 1);
    edges.push_back({u, 0});
    e[v].push_back((int)edges.size() - 1);
}

bool level(){
	for(int i=1;i<N;i++){
		dis[i]=-inf;
	}
	queue<int>q;
	q.push(s);
	dis[s]=0;
	while(q.size()){
		int u=q.front();
		q.pop();
		for(int id : e[u]){
			int v = edges[id].to;
			if(dis[v]==-inf && edges[id].cap){
				dis[v]=dis[u]+1;
				q.push(v);
			}
		}
	}
	return dis[t]!=-inf;
}

int dfs(int u,int pushed){
	if(pushed==0)return 0;
	if(t==u)return pushed;
	for(;b[u]<(int)e[u].size();b[u]++){
		int id = e[u][b[u]];
		int v = edges[id].to;
		if(dis[v]==dis[u]+1 && edges[id].cap){
			int tr=dfs(v,min(pushed,edges[id].cap));
			if(tr){
				edges[id].cap-=tr;
				edges[id^1].cap+=tr;
				return tr;
			}
		}
	}
	return 0;
}

void dinic(){
	int res=0;
	while(level()){
		memset(b,0,sizeof(b));
		while(int flow=dfs(s,inf)){
			if(flow==0)break;
			res+=flow;
		}
	}
	cout<<res<<endl;
	return;
}


char a[N][N];

int r,c,T;

int idx,f[N][N],num[N][N];

bool check(int x,int y){
    if(x<=0||x>r||y<=0||y>c)return 0;
    if(a[x][y]!='.'&&a[x][y]!='O'&&a[x][y]!='P')return 0;
    return 1;
}

int id(int x,int y){
    return (x-1)*c+y;
}

vector<pii>O,P;

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
    cin>>r>>c>>T;
    F(i,1,r){
        F(j,1,c){
            cin>>a[i][j];
            if(a[i][j]=='.'){
                continue;
            }
            if(a[i][j]=='*'){
                continue;
            }
            if(a[i][j]=='P'){
                num[i][j]=++idx;
                P.pb({i,j});
            }
            if(a[i][j]=='O'){
                num[i][j]=idx+=T;
                O.pb({i,j});
            }
        }
    }
    F(i,1,r*c){
        F(j,1,r*c){
            f[i][j]=inf;
        }
    }
    F(i,1,r){
        F(j,1,c){
            if(check(i,j)&&check(i,j+1)){
                f[id(i,j)][id(i,j+1)]=1;
                f[id(i,j+1)][id(i,j)]=1;
            }
            if(check(i,j)&&check(i+1,j)){
                f[id(i,j)][id(i+1,j)]=1;
                f[id(i+1,j)][id(i,j)]=1;
            }
        }
    }
    F(k,1,r*c){
        F(i,1,r*c){
            F(j,1,r*c){
                f[i][j]=min(f[i][j],f[i][k]+f[k][j]);
            }
        }
    }
    // F(i,1,r*c){
    //     F(j,1,r*c){
    //         cout<<f[i][j]<<" ";
    //     }
    //     cout<<endl;
    // }
    n=O.size()*T+P.size()+2;
    for(pii i:P){
        int x=i.first,y=i.second;
        add_edge(n-1,num[x][y],1);
        for(pii j:O){
            int tox=j.first,toy=j.second;
            if(f[id(x,y)][id(tox,toy)]>=inf){
                continue;
            }
            F(k,f[id(x,y)][id(tox,toy)],T){
                add_edge(num[x][y],num[tox][toy]-T+k,1);
            }
        }
    }
    for(pii i:O){
        int x=i.first,y=i.second;
        F(k,1,T){
            add_edge(num[x][y]-T+k,n,1);
        }
    }
    s=n-1;
    t=n;
    dinic();




    Luogu _DEQUE_;
}
```


### 插曲
![](https://i.imgs.ovh/2026/11/18/0df7633414e1b7bda5cdd0ddfc54d471.png)

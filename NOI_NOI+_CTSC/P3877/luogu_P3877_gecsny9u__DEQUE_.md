好玩的网络流题。  
### 题意简述  
有一些空地，你要求是否可以通过若干个回路覆盖所有空地，且不同回路不能经过同一空地，非空地不能被经过。

### 思路  
挺经典的 trick。  
路径覆盖问题考虑网络流。

我们先对地图进行黑白染色。  
考虑拆回路为若干条件。显然一个回路上的黑白格数量相同，那我们就可以单独拎出来每一对黑白格的贡献，然后统计。并且我们注意到一个回路上的点的度数一定是 $2$，控制很简单，每个空地与源点或汇点的连边流量一定是 $2$。  
至于黑白格贡献，这个很简单，我们让源点连向所有空地黑格，所有空地白点连向汇点，流量直接赋值为 $2$。  
你还会发现每个空地下一步走到的点与自己相邻，所以相邻之间的点考虑连边，由于源点连的是黑格，所以让黑格连向白格即可，流量直接赋值为 $1$。  
最大流如果等于空地数，即所有点都被覆盖了，那么就存在解。  
但如果直接交的话会只有八十分，所以我们要思考哪里出了问题。  
这里就很显然了，如果黑白空地格的数量不同，我们的建边还是会跑出来正确答案，但是它是不可能有解的，我们要特判掉。

### 思路证明  
我们先观察每个空地黑格：  
能流到黑格的流量显然为 $2$，所以黑格连向的白格最多有两个。  
然后再观察每个空地白格：  
能流到白格的流量最多为 $4$，我们流向汇点的流量可以控制到 $2$，这样我们就解决了度的问题。

我们发现我们建的图中的增广路是依次经过源点，黑格，白格，汇点的，所以每次找到增广路就是连接了这两个点，这么找出的增广路对最大流的贡献是 $1$。  
显然每一对黑白格都会被计算一次贡献，所以最大流乘以二得到的就是覆盖到的点数。  
当其等于全部空地数时，即存在方案，否则不存在。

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

const int G=3,N=1e3+5;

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
    e[u].push_back(edges.size()-1);
    edges.push_back({u, 0});
    e[v].push_back(edges.size()-1);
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
		for(int id:e[u]){
			int v = edges[id].to;
			if(dis[v]==-inf&&edges[id].cap){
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
	for(;b[u]<e[u].size();b[u]++){
		int id=e[u][b[u]];
		int v=edges[id].to;
		if(dis[v]==dis[u]+1&&edges[id].cap){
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

int dinic(){
	int res=0;
	while(level()){
		memset(b,0,sizeof(b));
		while(int flow=dfs(s,inf)){
			if(flow==0)break;
			res+=flow;
		}
	}
	return res;
}

int nn,mm;

char a[N][N];

int f(int x,int y){
    return (x-1)*mm+y;
}

bool check(int x,int y){
    if(x<=0||x>nn||y<=0||y>mm)return 0;
    if(a[x][y]=='#')return 0;
    return 1;
}

void solve(){
    F(i,1,N-1)e[i].clear();
    cin>>nn>>mm;
    int s1=0,s2=0;
    F(i,1,nn){
        F(j,1,mm){
            cin>>a[i][j];
            if(a[i][j]=='.'){
                if((i+j)%2){
                    s1++;
                }else{
                    s2++;
                }
            }
        }
    }
    if(s2!=s1){
        cout<<"NO"<<endl;
        return;
    }
    F(i,1,nn){
        F(j,1,mm){
            if(a[i][j]=='.'){
                if((i+j)%2){
                    if(check(i,j+1)){
                        add_edge(f(i,j),f(i,j+1),1);
                    }
                    if(check(i,j-1)){
                        add_edge(f(i,j),f(i,j-1),1);
                    }
                    if(check(i+1,j)){
                        add_edge(f(i,j),f(i+1,j),1);
                    }
                    if(check(i-1,j)){
                        add_edge(f(i,j),f(i-1,j),1);
                    }
                    add_edge(nn*mm+1,f(i,j),2);
                }else{
                    add_edge(f(i,j),nn*mm+2,2);
                }
            }
        }
    }
    n=nn*mm+2,s=n-1,t=n;
    if(dinic()==s1*2){
        cout<<"YES"<<endl;
    }else{
        cout<<"NO"<<endl;
    }
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
    int T;
    cin>>T;
    while(T--){
        solve();
    }





    Luogu _DEQUE_;
}
```

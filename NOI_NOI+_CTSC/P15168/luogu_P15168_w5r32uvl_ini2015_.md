我好菜啊/ll。

称两个人分别是 Alice 和 Bob。

首先你发现 Bob 操作 $i-1$ 次后，序列被划分成了若干个段，段长之和是 $m-i+1$，于是你最长段最短是 $\lceil \frac{m-i+1}{i}\rceil=\lfloor \frac{m}{i}\rfloor$。

大胆猜测 Alice 赢的充要条件是 $x_i\le \lfloor \frac{m}{i}\rfloor$。

然后我们尝试构造 Bob 的策略，假设存在一个 $j,x_j>\lfloor \frac{m}{j}\rfloor$，那么我们可以尽可能均匀地把序列分割开，发现由于前面 $x_k\ge x_j$，我们可以把所有 $x_j$ 的倍数割开，容易发现每个区间里面都存在 $x_j$ 的倍数，这样 Bob 就能过关。
::::info[code]
```
const int N=5e3+5,inf=1e9+7;
int n,m,T;
int a[N];
bool check(){
    for(int i=1;i<=n;i++)
        if(a[i]>m/i)return false;    
    return true;
}
void Alessia(){
    cout<<"Alessia"<<endl;
    priority_queue<pii> q;
    q.push(mkp(m,1));
    for(int i=1;i<=n;i++){
        int l=q.top().se,u=q.top().fi,r=l+u-1; q.pop();
        cout<<a[i]<<' '<<l<<endl;
        int t; cin>>t;
        q.push(mkp(t-l,l));
        q.push(mkp(r-t,t+1));
    }
}
bool vis[N];
void Bernardo(){
    cout<<"Bernardo"<<endl;
    int tag=0;
    for(int i=1;i<=n;i++)
        if(a[i]>m/i)tag=i;  
    for(int i=1;i<=n;i++){
        int x,y; cin>>x>>y;
        x=x+y-1; swap(x,y);
        bool fl=0;
        for(int i=x;i<=y;i++)if(vis[i]){cout<<i<<endl; fl=1;}
        for(int i=x;i<=y;i++)if(!fl){
            if(i%a[tag]==0){
                cout<<i<<endl; vis[i]=1,fl=1;
            }
        }
        if(!fl)cout<<x<<endl;
    }
}
int main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++)cin>>a[i];
    sort(a+1,a+1+n); reverse(a+1,a+1+n);
    if(check())Alessia();
    else Bernardo();
    return 0;
}
//  Think twice,code once
```
::::

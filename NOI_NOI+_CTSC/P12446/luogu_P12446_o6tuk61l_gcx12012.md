### 前言
场切了，但是浪费掉了很多时间，菜还得多练。
### Solution
详细讲一下本人的赛时思路。

考虑到询问次数上限是 $4n$，于是直接排除分治等询问次数为单 $\log$ 的做法。

一开始容易想到将整个排列 $p$ 求出来再处理交互库的询问，但是我们只能获取区间次大值的信息，因此这是困难的。

然后考虑一下从特殊性质 B 入手：$p_1=n$。我们设 $pos_i$ 为数字 $i$ 在排列中出现的下标，此时 $pos_{n-1}$ 是好求的，用一次询问即可解决。

这时候我们设已知的 $pos_i$ 和 $0$ 和 $n+1$ 作为断点，并引入时间戳 $tim_i$ 表示位置 $i$ 的断点在什么时候确定。显然 $tim_i$ 越小，该数越大。

假设我们已经确定了若干断点，我们不知道某个区间的次大值，当且仅当区间内包含 $<2$ 个断点。考虑求出两个**相邻**断点内的区间最大值，这是好求的，直接将该区间加上其中一个断点询问即可。然后相邻两个最大值的大小关系也是好求的，将两个最大值所在下标作为区间的两个端点查询即可，因为隔在它们中间的断点的数一定比它们两个都大。如果两个最大值不相邻则它们的大小关系不影响区间次大值的结果。此时先加的断点一定是比较大的那个数。

我们确定了这样的偏序关系之后，任取一个不被其它位置约束的点作为新添加的断点，就这样一直加到所有断点/时间戳确定为止，然后直接对 $tim$ 求区间次小值即可。这样的询问次数大约是 $2n$。

考虑正解，发现只比特殊性质 B 多一个确定 $pos_n$，这也是好做的，直接以 $pos_{n-1}$ 作为区间的其中一个端点查询即可。

总的查询次数大约是 $3n$，对询问加上记忆化完全可以通过。

赛时写的代码有点丑。
```
int n,q;

ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
int a[N][N],b[N],tot=0,to[N];
int tim[N],cnt=2;
vector<int >pos;
int ask(int x,int y){
	if(x>y) swap(x,y);
	if(a[x][y]) return a[x][y];
	cout<<"? "<<x<<' '<<y<<endl;
	int z;
	cin>>z;
	a[x][y]=z;
	return z;
}

int main()
{
    //freopen("gcx.in","r",stdin);
    //freopen("gcx.out","w",stdout);
    cin>>n;
    pos.pb(0);
    pos.pb(n+1);
    int p1=ask(1,n),p2=-1;
    tim[p1]=2,pos.pb(p1);
    Rof(i,p1-1,1){
    	if(ask(i,p1)==p1){
    		p2=i;
    		break;
    	}
    }
    if(p2==-1){
    	For(i,p1+1,n){
    		if(ask(i,p1)==p1){
    			p2=i;
    			break;
    		}
    	}
    }
    pos.pb(p2);
    tim[p2]=1;
    sort(pos.begin(),pos.end());
    while(pos.size()<n+2){
    	tot=0;
    	memset(to,0,sizeof(to));
    	for(int i=1;i<pos.size();i++){
    		if(pos[i]-pos[i-1]<=1) continue;
    		int now=(pos[i-1]==0?ask(1,pos[i]):ask(pos[i-1],pos[i]-1));
    		b[++tot]=now;
    		to[now]=i;
    	}
    	For(i,1,tot){
    		For(j,i+1,tot){
    			if(abs(to[b[i]]-to[b[j]])>1) continue;
    			if(!a[b[i]][b[j]]) a[b[i]][b[j]]=a[b[j]][b[i]]=ask(b[i],b[j]);
    			if(a[b[i]][b[j]]==b[j]) swap(b[i],b[j]);
    		}
    	}
    	For(i,1,1) tim[b[i]]=++cnt,pos.pb(b[i]);
    	sort(pos.begin(),pos.end());
    }
    For(i,1,n) if(!tim[i]) tim[i]=++cnt;
    cout<<"!"<<endl;
    cin>>q;
    while(q--){
    	int x,y;
    	cin>>x>>y;
    	int mx=1e5,mx2=1e5;
    	For(i,x,y) mx=min(mx,tim[i]);
    	For(i,x,y) if(tim[i]!=mx) mx2=min(mx2,tim[i]);
    	For(i,x,y){
    		if(tim[i]==mx2){
    			cout<<i<<endl;
    			break;
    		}
    	}
    }
   	return 0;
}
```

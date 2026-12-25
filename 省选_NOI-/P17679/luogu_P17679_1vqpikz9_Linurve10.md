$(\min,+)$ 矩阵优化 dp 板子题。

考虑先设一个暴力 dp，设 $dp_{i,j}$ 表示已选 $i$ 个字符串，最后一个选的字符串为 $j$ 的最小代价。则：

$$dp_{i,j}=\min_{k=1}^n dp_{i-1,k}+cost_j+calc_{tail_k,head_j}$$

其中 $cost_j$ 是打完第 $j$ 个字符串的代价，$calc_{tail_k,head_j}$ 表示从第 $k$ 个字符串的结尾字符走到第 $j$ 个字符串的开头字符的代价。

考虑优化这个 dp，发现我们不关心选了哪个字符串，只关心它们的开头与结尾字符。于是可以设一个新的 $dp_{i,j}$ 表示选了 $i$ 个字符串，结尾字符为 $j$ 的最小代价，则：

$$dp_{i,j}=\min_{k=1}^{26} dp_{i-1,k}+val_{k,j}$$

其中 $val_{k,j}=\min_{tail_i=j} cost_i+calc_{k,head_i}$，这个可以预处理。

发现这就是 $(\min,+)$ 矩阵的基本形式，直接套个板子即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5,inf=1e18;
const int Mat=26;
int n,m;
int a[50][50],b[50][2],val[N];
int dis[50][50];
string str[N];
struct Matrix{
	int a[Mat+5][Mat+5];
	Matrix (){memset(a,0x3f,sizeof a);}
	void init(){
		for(int i=1;i<=Mat;i++) a[i][i]=0;
	}
	Matrix operator*(const Matrix &p)const{
		Matrix res;
		for(int i=1;i<=Mat;i++){
			for(int j=1;j<=Mat;j++){
				for(int k=1;k<=Mat;k++){
					res.a[i][j]=min(res.a[i][j],a[i][k]+p.a[k][j]);
				}
			}
		}
		return res;
	}
}A;
Matrix ksm(Matrix x,int y){
	Matrix res;
	res.init();
	while(y){
		if(y&1) res=res*x;
		x=x*x,y>>=1;
	}
	return res;
}
signed main(){
    scanf("%lld%lld",&n,&m);
    for(int i=1;i<=n;i++) cin>>str[i];
    for(int i=1;i<=3;i++){
        char op;
        for(int j=1;j<=9;j++){
            op=getchar();
            if((op<'a'||op>'z')&&op!=' ') op=getchar();
            if(op!=' ') b[op-'a'][0]=i,b[op-'a'][1]=j;
        }
    }
    for(int i=0;i<26;i++){
        for(int j=0;j<26;j++) a[i][j]=abs(b[i][0]-b[j][0])+abs(b[i][1]-b[j][1]);
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<str[i].size();j++) val[i]+=a[str[i][j-1]-'a'][str[i][j]-'a'];
    }
    memset(dis,0x3f,sizeof dis);
    for(int i=1;i<=n;i++){
        for(int j=0;j<26;j++){
            dis[j][str[i][str[i].size()-1]-'a']=min(dis[j][str[i][str[i].size()-1]-'a'],a[j][str[i][0]-'a']+val[i]);
        }
    }
    for(int i=0;i<26;i++){
        for(int j=0;j<26;j++) A.a[i+1][j+1]=dis[i][j];
    }
    Matrix res;int ans=inf;
    res=ksm(A,m);
    for(int i=1;i<=26;i++){
        for(int j=1;j<=26;j++) ans=min(ans,res.a[i][j]);
    }
    printf("%lld\n",ans);
    return 0;
}
```

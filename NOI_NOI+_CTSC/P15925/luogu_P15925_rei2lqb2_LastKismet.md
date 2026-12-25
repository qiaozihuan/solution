顺序枚举，设计 $f(i,j,k,0/1)$ 表示考虑到 $i$，有 $j$ 个出现过一次的未钦定颜色的数和 $k$ 个出现过一次的已经钦定颜色的数（预先把两次都已给出的数删掉），当前最后一个数是否首次出现，的配对方案数，先不确定具体颜色只配对，最后给两次均为出现的颜色统一算一个阶乘即可。转移不能和相邻的配对，同时两个钦定了颜色的不能配对，别无限制，实现是容易的。

```cpp
const int N=205;

int n,x[N];
mint f[N][N][N][2],fc[N];
int c[N],c0,c2;

void INIT(){}
void MAIN(){
	read(n);
	fc[0]=1;rep(i,1,n)fc[i]=fc[i-1]*i;
	rep(i,1,n)c[i]=0;
	rep(i,1,n<<1)read(x[i]),++c[x[i]];
	c0=c2=0;rep(i,1,n)c0+=c[i]==0,c2+=c[i]==2;
	MSET(f,0);
	f[0][0][0][0]=1;
	int m=n-c2,cx=0;
	rep(i,1,n<<1){
		if(x[i]&&c[x[i]]==2)rep(j,0,m)rep(k,0,m-j)rep(l,0,1)f[i][j][k][0]+=f[i-1][j][k][l];
		else{
			if(x[i]){rep(j,0,m)rep(k,0,m-j)rep(l,0,1)if(f[i-1][j][k][l].x){
				if(j+k+(cx-j-k)/2<m)f[i][j][k+1][1]+=f[i-1][j][k][l];
				if(j)f[i][j-1][k][0]+=f[i-1][j][k][l]*(j-(l&&!x[i-1]));
			}}else rep(j,0,m)rep(k,0,m-j)rep(l,0,1)if(f[i-1][j][k][l].x){
				if(j+k+(cx-j-k)/2<m)f[i][j+1][k][1]+=f[i-1][j][k][l];
				if(j)f[i][j-1][k][0]+=f[i-1][j][k][l]*(j-(l&&!x[i-1]));
				if(k)f[i][j][k-1][0]+=f[i-1][j][k][l]*(k-(l&&x[i-1]));
			}++cx;
		}
	}
	put(f[n<<1][0][0][0]*fc[c0]);
}
```

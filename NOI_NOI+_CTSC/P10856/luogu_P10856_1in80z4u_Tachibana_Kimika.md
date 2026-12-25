观察题目中操作的性质，不难发现可以对每次操作的 $x$ 按位考虑，位与位之间不会互相影响，且对某一位操作两次会还原。所以我们可以只用一个数 $x$ 来保存整个区间的信息。

更深一步发掘性质，我们发现对于某一位修改，等同于把若干个连续，长为 $2^k$ 的子段进行交换（1 和 2 交换，3 和 4 交换，以此类推）。可以从异或的角度进行理解。

这个时候我们可以得到一个 $O(n^2)$ 的暴力，具体来说，预处理每种不同的 $x$ 会把区间变成什么样子，然后预处理前缀里有多少颜色段，查询的时候就可以 $O(1)$ 回答询问。

我们又得到一种 $O(n^2)$ 的暴力，具体来说，我们用一颗线段树，每次暴力 swap 交换左右儿子，然后上层重构。

好熟悉啊，有两种 $O(n^2)$ 的暴力，这个时候我们是不是该考虑根号分治了。具体地应该算是分块，我们对于每一块暴力预处理出所有小于 $\sqrt n$ 的操作（也就是只考虑前 $\frac{k}{2}$ 位），然后对于大于 $\sqrt n$ 的操作，我们暴力 swap，就可以做到单次询问 $O(\sqrt n)$，也就是总复杂度 $O(n\sqrt n)$，或者 $O(2^{\frac{3}{2}k})$。

实际跑的时候有一点卡常，洛谷上挺好过的，梦熊机子就不一定了（但是我还是过了）。

```cpp
#include<bits/stdc++.h>
#define int unsigned int
using namespace std;
const int N=262244,M=522,B=522;
int _abs(int x){if(x<0) return -x; return x;}

char *p1,*p2,buf[100000];
#define nc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
int read(){
    int x=0,f=1;
    char ch=nc();
    while(ch<48||ch>57) ch=nc();
    while(ch>=48&&ch<=57) x=x*10+ch-48,ch=nc();
   	return x*f;
}
void write(int x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
    return;
}//用了一个奇技淫巧快读

int a[N];
//int tmp[M][N];
int tmp[N];
int pos[N],st[M],ed[M];
int lft[M][B],rgt[M][B],cnt[M][B];
int siz;

int tb(int p,int cover){
	return p^cover;
}//这个的意思是，当前序列被cover 操作，p这个位置实际上代表的位置是
//为什么需要这个函数？
//因为我们没法把空间开到n根号n（会炸，我试过）
//所以不能存下n根号n种不同的序列
//只能做一个变换来得到被修改过后的序列

int cb(int bp,int cover){
	return pos[st[bp]^cover];
}
//这个跟上面大差不差
//只是改成当前块操作后会变成哪个块了而已
//实现方法就是在块内随便找一个点，做上面的变换
//然后再返回这个点所在块

//这个貌似也可以直接预处理，因为空间是根号平方的。

int query(int l,int r,int cover){
	if(l>r) swap(l,r);
	int bl=pos[l],br=pos[r];
	int down=cover&(siz-1);//down是操作的前k/2位
	if(bl==br){//同一块内暴力
		int ans=1;
		for(int i=l+1;i<=r;i++){
			if(a[tb(i-1,cover)]!=a[tb(i,cover)]) ans++;
		}//注意所有的下标全部都要变换
		
		return ans;
	}
	
	int ans=1;
	for(int i=l+1;i<=ed[bl];i++) if(a[tb(i-1,cover)]^a[tb(i,cover)]) ans++;//散块暴力
	int lst=a[tb(ed[bl],cover)]; 
	for(int i=bl+1;i<br;i++){//整块操作
		int nowb=cb(i,cover);
		if(!(lft[nowb][down]^lst)) ans--;//块与块合并
  //这边用了一些奇技淫巧，就是a!=b可以写成a^b，不知道会不会快
		ans+=cnt[nowb][down]; lst=rgt[nowb][down];
	}
	if(a[tb(st[br],cover)]^lst) ans++;//块与散块合并
	for(int i=st[br]+1;i<=r;i++) if(a[tb(i-1,cover)]^a[tb(i,cover)]) ans++;//散块暴力
	return ans;
}

inline void fake_main(){
	int t,k,m; t=read(); k=read(); m=read();
	int n=(1<<k);
	for(int i=0;i<n;i++) a[i]=read();
	siz=(1<<(k/2));
	
	for(int i=0;i<n;i++) pos[i]=i/siz+1;
	for(int i=1;i<=pos[n-1];i++) st[i]=siz*(i-1),ed[i]=siz*i-1;
	//上面都是分块
	for(int i=0;i<siz;i++){//暴力预处理小于根号的询问
		for(int j=0;j<n;j++) tmp[j]=a[j];
		
		for(int j=0;j<n;j++) if(j<(j^i)) swap(tmp[j],tmp[j^i]);//暴力swap
		
		//cout<<"case "<<i<<"\n";
		//for(int j=0;j<n;j++) cout<<tmp[j]<<" "; cout<<"\n";
		
		for(int j=1;j<=pos[n-1];j++){
			cnt[j][i]=1;
			for(int r=st[j]+1;r<=ed[j];r++){
				if(tmp[r-1]^tmp[r]) cnt[j][i]++;
			}
			lft[j][i]=tmp[st[j]];
			rgt[j][i]=tmp[ed[j]];
      //预处理块内颜色段个数，左边颜色和右边颜色，都是老生常谈了。
		}
	}	
	
	//for(int i=0;i<n;i++) cout<<tmp[1][i]<<" "; cout<<"\n";
	
	///cout<<lft[2][1]<<" "<<rgt[2][1]<<"\n";
	
	int lst=0,cover=0;
	for(int i=1;i<=m;i++){
		int op; op=read();
		if(op==1){
			int x; x=read();
			if(t) x=x^lst;
			cover^=x;//我们直接用一个 cover 变量记录当前序列，不需要显式的修改
		}else{
			int l,r; l=read(); r=read();
			if(t){
				l=l^lst; r=r^lst;
			}
			lst=query(l,r,cover);
			write(lst); puts("");
		}
	}
	
}


signed main(){
	//ios::sync_with_stdio(false);
	//cin.tie(0); cout.tie(0);
	int t; t=1;
	while(t--) fake_main();
}

```

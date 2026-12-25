挺简单的。

首先观察到合法的 $l$ 不多，因为一定有 $l|n$ 或 $l|m$，远少于 100 个，于是如果可以在 $O(nm)$ 的复杂度内判断一个 $l$ 是否合法就行了。

但是此时我们只知道了 $l$ 而不知道这个模板长什么样。怎么办呢？对于这种“找出一个满足若干个限制的东西”的问题，一般有一个方法是找到一种一个限制来缩小这个东西可能的范围。

具体地，对于这一题，考虑 $(1,1)$ 这个位置，要不 $(1,1)$ 到 $(1,l)$ 是一个模板，要不 $(1,1)$ 到 $(l,1)$ 是一个模板。只有这两种模板是可能可行的。于是只用判断这两种。

然后考虑一行一行枚举，如果有没填的位置 $(x,y)$ 就以它为模板的一端，填上一个模板，填完了再到下一行。此时会出现一个问题：如果一个位置既可以横着填又可以竖着填怎么办？事实上，此时一定是横着填。

为什么？首先如果模板内字符全部相同显然可以。否则，不妨设当前位置的元素 $S_{x,y}=a$，考虑模板中第一个不为 $a$ 的位置 $i$，则若这里竖着填，$S_{x+i-1,y}$ 一定无法被满足，因为它上面一排已经被填满，左边距离它最近的填了的格子也不足以横着填一个模板。

于是对于每个位置这样暴力判断即可。暴力判断可行的原因是，对于一个没填的位置，要不以 $O(l)$ 的时间代价填上 $l$ 个位置，要不判断无解直接 return，均摊是 $O(1)$ 的。总复杂度 $O(nmd(n))$。

code：

```cpp
int n,m,a[N][N],b[N];
bool vis[N][N];
char s[N];
vector<int> ans;
bool check1(int x,int y,int l){
	rep(i,y,y+l-1){
		if(vis[x][i]||a[x][i]!=b[i-y+1]||i>m){
			return 0;
		}
	}
	return 1;
}
bool check2(int x,int y,int l){
	rep(i,x,x+l-1){
		if(vis[i][y]||a[i][y]!=b[i-x+1]||i>n){
			return 0;
		}
	}
	return 1;
}
bool check(int l){
	mems(vis,0);
	rep(i,1,n){
		rep(j,1,m){
			if(vis[i][j]){
				continue;
			}
			if(check1(i,j,l)){
				rep(k,j,j+l-1){
					vis[i][k]=1;
				}
			}else if(check2(i,j,l)){
				rep(k,i,i+l-1){
					vis[k][j]=1;
				}
			}else{
				return 0;
			}
		}
	}
	return 1;
}
void Yorushika(){
	read(n,m);
	rep(i,1,n){
		scanf("%s",s+1);
		rep(j,1,m){
			a[i][j]=s[j]-'a';
		}
	}
	rep(l,1,max(n,m)){
		if(n%l&&m%l){
			continue;
		}
		if(l<=m){
			rep(i,1,l){
				b[i]=a[1][i];
			}
			if(check(l)){
				ans.eb(l);
				continue;
			}
		}
		if(l<=n){
			rep(i,1,l){
				b[i]=a[i][1];
			}
			if(check(l)){
				ans.eb(l);
			}
		}
	}
	printf("%d\n",(int)ans.size());
	for(int i:ans){
		printf("%d ",i);
	}
}
signed main(){
	int t=1;
	//read(t);
	while(t--){
		Yorushika();
	}
}
```

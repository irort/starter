# 如何开始编写 ebuild 以及向 gentoo-zh overlay 发 PR

## 0. 前提

开始前请确保已具备以下环境:

- 已安装 Gentoo Linux
- 任意文本编辑器 (如 `app-editors/vim`)
- `dev-vcs/git`、`dev-util/pkgcheck`、`dev-util/pkgdev`

可选:

- `dev-util/github-cli`

## 1. 在 GitHub 上 fork 仓库

将 [gentoo-zh/overlay](https://github.com/gentoo-zh/overlay) fork 到你自己的账户下。

> [!TIP]
> 建议 fork 时把仓库重命名为 `gentoo-zh`, 与后续克隆目录保持一致。
> 
> 若已安装 `dev-util/github-cli`, 可执行:
> ```bash
> gh repo fork gentoo-zh/overlay --fork-name gentoo-zh --clone
> ```
> 该命令等价于在 GitHub 上 fork 并完成第 2 步的克隆。

## 2. 将 fork 仓库克隆到本地, 并添加新的 remote repo

```bash
git clone https://github.com/<你的用户名>/gentoo-zh.git
cd gentoo-zh
git remote add upstream https://github.com/gentoo-zh/overlay.git
```

## 3. fetch 到最新

```bash
git fetch upstream
```

## 4. 切换到一个新的分支下

```bash
git checkout -b <新分支名> upstream/master
```

## 5. 在新的分支编写修改 ebuild 并提交

```bash
# 创建新的软件包路径, 如果是修改已有的软件包, 可以跳过这步
mkdir -pv <软件包类别>/<软件包名>

cd <软件包类别>/<软件包名>
# 选择你喜欢的编辑器即可, 这里使用 vim 编辑主要是为了获取 ebuild 模板
# 记得替换 foo-1.0.0 为你打包的软件名以及版本号
vim foo-1.0.0.ebuild
```

ebuild 模板:

```bash
# Copyright 2026 Gentoo Authors
# Distributed under the terms of the GNU General Public License v2

EAPI=8

DESCRIPTION=""
HOMEPAGE=""
SRC_URI=""

LICENSE=""
SLOT="0"
KEYWORDS="~amd64"

DEPEND=""
RDEPEND="${DEPEND}"
BDEPEND=""
```

各变量说明:

| 变量 | 说明 |
| --- | --- |
| `DESCRIPTION` | 填写软件的简短描述(不超过 80 个字符) |
| `HOMEPAGE` | 填写软件的主页网址, 一般是 GitHub 项目地址; 如有多个可以分行 |
| `SRC_URI` | 软件的源代码压缩包或者二进制包的下载地址 |
| `LICENSE` | 参考软件项目仓库使用的许可证 |
| `SLOT` | 一般情况下不用更改, 在重大版本更新以及多版本是否能够共存时需要考虑 |
| `KEYWORDS` | 表明软件包的适用性和稳定性, 详见 https://devmanual.gentoo.org/keywording/concepts/index.html |
| `DEPEND` / `BDEPEND` | 见 https://devmanual.gentoo.org/general-concepts/dependencies/index.html#build-dependencies |
| `RDEPEND` | 运行该软件所需的依赖项, 包含动态连接库以及相关解释器(对于解释型语言)等 |

`SRC_URI` 如果文件名只有版本号, 需要使用 `->` 重命名文件, 例如:

```bash
# 原始下载地址
https://github.com/stalwartlabs/vandelay/archive/refs/tags/v1.1.0.tar.gz
# 写为
SRC_URI="https://github.com/stalwartlabs/vandelay/archive/refs/tags/v{PV}.tar.gz -> ${P}.tar.gz"
```

> [!TIP]
> 额外信息: 如果你想要填写该软件包的依赖, 可以在以下位置查找:
> GitHub 项目仓库的 `README`, [Arch User Repository](https://aur.archlinux.org/) 同名软件包的 PKGBUILD 的 `makedepends` 和 `depends` 部分,
> 项目仓库 release 中的 `.deb` 包解压后 `control.tar.xz` 的 `control` 的 `Depends` 部分,
> 使用 `ldd <软件包可执行文件路径>` 并使用 `equery b <ldd输出中的动态连接库路径>` (`equery` 来自 `app-portage/gentoolkit`)
>
> 填写、修改上面这些变量只是最基本的。有些情况下需要额外的操作才能让软件包按照预期解压、编译、安装, 这时你得学习怎么写 ebuild 阶段函数,
> 看看同类别的同语言(或者使用相同 eclass)的软件包, 结合 AUR 上 PKGBUILD 的构建步骤和项目仓库 action file, 来决定这个软件包怎么写。
> 如果你在编写 ebuild 时遇到困难, 欢迎与我们联系 https://gentoozh.org/channels/

测试与安装:

```bash
# 在编写 ebuild 后, 测试获取和解压上游源码包
GENTOO_MIRRORS="" ebuild ./foo-1.0.0.ebuild manifest clean unpack

# 需要以 root 身份执行
# 运行测试和安装步骤(安装软件到 ${D}, 默认路径是 /var/tmp/portage/<类别>/<软件包名-版本>/image)
ebuild foo-1.0.0.ebuild clean test install
# 将软件包实际安装到当前系统
ebuild foo-1.0.0.ebuild clean install merge
```

生成 metadata.xml:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE
pkgmetadata SYSTEM "https://www.gentoo.org/dtd/metadata.dtd">
<pkgmetadata>
	<maintainer type="person">
		<email><这里写你的email></email>
		<name><你的昵称></name>
	</maintainer>
	<upstream>
		<remote-id type="github"><软件仓库路径, 一般为: 开发者/项目名></remote-id>
	</upstream>
</pkgmetadata>
```

提交与检查:

```bash
# 将当前目录加到暂存区
git add -- .

# 提交
# 添加新软件包一般填写: 类别/软件包名: new package, add 版本号
git commit -s
# 或者
pkgdev commit -s

# 推送之前, 扫描当前软件包是否有 QA 问题
pkgcheck scan --commits --net
```

> [!NOTE]
> 参考:
> - https://wiki.gentoo.org/wiki/Basic_guide_to_write_Gentoo_Ebuilds
> - https://devmanual.gentoo.org/quickstart/
>
> ---
>
> - 关于编写 ebuild 过程中的变量, 见 https://devmanual.gentoo.org/ebuild-writing/variables/index.html
> - 编写 ebuild 过程中可能会使用到的工具 https://devmanual.gentoo.org/ebuild-writing/using-eclasses/index.html
> - ebuild 阶段函数 https://devmanual.gentoo.org/ebuild-writing/functions/index.html
> - 编写 ebuild 开发手册目录 https://devmanual.gentoo.org/ebuild-writing/index.html

## 6. 推送到自己仓库的新分支

```bash
git push --set-upstream origin <新分支名>
```

## 7. 在 GitHub 上发起 Pull Request

Pull Request 描述见 [CONTRIBUTING.md 的 PR 描述](https://github.com/gentoo-zh/overlay/blob/master/CONTRIBUTING.md#pull-request-%E6%8F%8F%E8%BF%B0)

## 8. 在 Pull Request 完成后, 切换回 master 分支并删除新分支

```bash
git checkout master
git branch -D <新分支名>
git push origin --delete <新分支名>
```

## 9. 后续提交

完成 fork 并保留本地 `gentoo-zh` 仓库后, 之后的贡献只需循环执行以下步骤:

1. `cd` 进入本地 `gentoo-zh` 仓库
2. 从第 3 步开始重复到第 8 步

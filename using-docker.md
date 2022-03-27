1. Install docker from its website https://docs.docker.com/get-docker/
2. Get the image for R-devel with clang, on debian
```
docker pull rhub/debian-clang-devel
```
3. Verify that you have it, with
```
docker images
```
4. Run the image, with
```
docker run -it --rm rhub/debian-clang-devel
```
and you will be in a linux session.
5. Install git with
```
apt install git-core
```
6. Clone oce with
```
git clone https://github.com/dankelley/oce.git
```
(note that you can use `git clone git@ETC` if you have local keys set up).  Doing that would let you push changes.
7. Now ... build it
8. Run R with
```
opt/R-devel/bin/R
```
to launch an R CLI.  You might want to do
```
remotes::install_github("dankelley/oce", ref="develop")
```
although that's a slow approach, requiring rebuilding.  Better, I think, to clone the oce git repo.




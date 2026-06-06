# tm - Emacs MIME support. Not needed for gnus >= 5.8.0
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-tm VERSION 1.42 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_tm "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME tm
  VERSION 1.42
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES gnus mh-e rmail vm mailcrypt mail-lib apel xemacs-base
    fsf-compat sh-script net-utils ecrypto texinfo
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"

  ELCS
    char-util.elc cless.elc gnus-art-mime.elc gnus-charset.elc
    gnus-mime.elc gnus-sum-mime.elc mel-b.elc
    mel-g.elc mel-q.elc mel-u.elc mel.elc message-mime.elc
    mime-setup.elc mu-bbdb.elc mu-cite.elc range.elc sc-setup.elc
    signature.elc texi-util.elc tl-atype.elc tl-list.elc tl-misc.elc
    tl-num.elc tl-seq.elc tl-str.elc tm-bbdb.elc tm-def.elc
    tm-edit-mc.elc tm-edit.elc tm-ew-d.elc tm-ew-e.elc tm-file.elc
    tm-ftp.elc tm-html.elc tm-image.elc tm-latex.elc tm-mail.elc
    tm-mh-e.elc tm-parse.elc tm-partial.elc tm-pgp.elc tm-play.elc
    tm-rmail.elc tm-setup.elc tm-tar.elc tm-text.elc tm-view.elc
    tm-vm.elc tmh-comp.elc tu-comment.elc tu-replace.elc
    latex-math-symbol.elc

  PRELOADS -l vm-version

  EXPLICIT_DOCS
    texi/tm-en.texi texi/tm-edit-en.texi texi/tm-view-en.texi
    texi/gnus-mime-en.texi texi/tm-mh-e-en.texi texi/tm-vm-en.texi
    texi/tm-ja.texi texi/tm-edit-ja.texi texi/tm-view-ja.texi
    texi/gnus-mime-ja.texi texi/tm-mh-e-ja.texi
)

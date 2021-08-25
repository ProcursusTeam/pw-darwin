PREFIX          ?= /usr
DESTDIR         ?=

all:
	@echo "Nothing to build"

clean:
	@echo "Nothing to clean"

install: install-adduser install-rmuser

install-adduser: adduser.sh adduser.8 adduser.conf.5
	install -d $(DESTDIR)/$(PREFIX)/sbin \
		$(DESTDIR)/$(PREFIX)/share/man/man5 \
		$(DESTDIR)/$(PREFIX)/share/man/man8
	install -m755 adduser.sh $(DESTDIR)/$(PREFIX)/sbin/adduser
	install -m644 adduser.8 $(DESTDIR)/$(PREFIX)/share/man/man8/adduser.8
	install -m644 adduser.conf.5 $(DESTDIR)/$(PREFIX)/share/man/man5/adduser.conf.5

install-rmuser: rmuser.sh rmuser.8
	install -d $(DESTDIR)/$(PREFIX)/sbin \
		$(DESTDIR)/$(PREFIX)/share/man/man8
	install -m755 rmuser.sh $(DESTDIR)/$(PREFIX)/sbin/rmuser
	install -m644 rmuser.8 $(DESTDIR)/$(PREFIX)/share/man/man8/rmuser.8

.PHONY: all install install-adduser install-rmuser clean

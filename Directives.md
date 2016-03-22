# Scope bindings

@ - use when you want to pass the value as it is



``<player-caption playername="Pete Sampras"/>``


``angular.module('sportingserviceApp').directive('playerCaption', function() {``
    ``return {``
        ``restrict: 'E',``
        ``replace: true,``
        ``scope: {``
            ``id: '@',``
            ``playername: '@',``
            ``logoUrl:'@'``
        ``},``
    ``};``
``});``
